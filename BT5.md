# Bài 5: Sáng tạo (Thiết kế Quy trình & Prompt cho Bộ Giới hạn Tần suất - Rate Limiter)

## 1. Ý đồ thiết kế quy trình 3 bước khép kín
Quy trình 3 bước này được thiết kế dựa trên nguyên lý tư duy từ **Bức tranh lớn (High-level Architecture)** xuống **Triển khai chi tiết (Low-level Implementation)**, đảm bảo hệ thống tài chính không chỉ chạy đúng mà còn chịu tải tốt trên môi trường đa máy chủ (Distributed).
- **Bước 1 (Khảo sát & Chọn thuật toán):** Thay vì bắt AI cắm đầu vào code ngay, ta dùng kỹ thuật *Multiple Options* để phân tích ưu/nhược điểm các thuật toán. Giúp kiến trúc sư chọn được chiến lược bảo vệ API phù hợp nhất trước khi đổ móng.
- **Bước 2 (Giải quyết bài toán phân tán bằng What-if):** Chuyển bối cảnh từ Local sang Distributed. Việc đưa ra rủi ro đa máy chủ ép AI phải nhìn nhận điểm yếu chết người của Local RAM, từ đó đề xuất được công nghệ lưu trữ tập trung với độ trễ thấp (Redis).
- **Bước 3 (Code Generation + CoT + Fallback):** Yêu cầu AI dùng kỹ thuật *Chain-of-Thought (CoT)* để tự minh bạch hóa logic (tạo key, tăng biến đếm, gỡ rác TTL). Đặc biệt, điểm sáng giá nhất của quy trình là yêu cầu **Fallback (Cơ chế chống sập chuyền)** - nếu khiên bảo vệ (Redis) vỡ, lõi thanh toán vẫn phải sống để khách hàng không bị gián đoạn.

---

## 2. Thiết kế Prompt và Log Chat Minh Chứng Thực Tế

Dưới đây là 3 lượt Prompt tương ứng với quá trình chat liên hoàn với AI và mã nguồn thực tế AI sinh ra.

### Lượt 1: Tư vấn và lựa chọn thuật toán (Multiple Options & Trade-offs)

> **👤 Lập Trình Viên (Prompt 1):** 
> "Tôi đang xây dựng chức năng Rate Limiting cho cổng API Gateway của ứng dụng tài chính SafePay. Quy tắc: Mỗi API Key chỉ được phép tối đa 100 requests / 1 phút. Quá giới hạn sẽ trả về mã lỗi HTTP 429.
> Hãy đóng vai trò System Architect, đề xuất cho tôi ít nhất 2 thuật toán phổ biến để giải quyết bài toán này. Hãy lập bảng so sánh (Trade-offs) chi tiết về ưu điểm, nhược điểm và độ phức tạp khi triển khai trong Java."

**🤖 AI Phản Hồi:**
Chào bạn, để bảo vệ API Gateway, hai thuật toán kinh điển và phổ biến nhất là **Fixed Window Counter** và **Token Bucket**.

**Bảng So sánh Đánh đổi (Trade-offs):**

| Tiêu chí | Fixed Window Counter (Cửa sổ cố định) | Token Bucket (Xô thẻ) |
| :--- | :--- | :--- |
| **Cơ chế hoạt động** | Chia dòng thời gian thành các khối 1 phút cố định. Đếm số request trong khung đó. Qua phút mới reset về 0. | Bỏ thẻ (token) vào xô liên tục theo tốc độ cấu hình. Mỗi request lấy ra 1 thẻ. Hết thẻ thì chặn. |
| **Ưu điểm** | Cực kỳ dễ hiểu, dễ code. Tốn rất ít bộ nhớ. | Traffic mượt mà hơn, xử lý cực tốt các đợt tải đột biến (Burst traffic) trong giới hạn xô. |
| **Nhược điểm** | Lỗi "Spike ranh giới": Khách có thể gửi 100 req ở giây 59 và 100 req ở giây 01 -> Vọt lên 200 req/2 giây, đâm thủng hệ thống. | Code phức tạp, đòi hỏi phải tính toán thời gian trôi qua để châm thêm token. |
| **Độ phức tạp Java** | Rất thấp (Low) | Trung bình (Medium) |

---

### Lượt 2: Phân tích kịch bản phân tán (What-if Scenario)

> **👤 Lập Trình Viên (Prompt 2):** 
> "Phân tích giả định (What-if): Nếu ứng dụng SafePay hiện đang chạy trên cụm 3 máy chủ (Distributed System) đứng sau một Load Balancer, thì việc lưu trữ biến đếm (Rate limit) ở bộ nhớ cục bộ (Local memory như `ConcurrentHashMap`) sẽ bị sai lệch hoàn toàn. 
> Hãy đề xuất giải pháp kiến trúc sử dụng **Redis** làm kho lưu trữ tập trung để đồng bộ bộ đếm giữa 3 máy chủ này."

**🤖 AI Phản Hồi:**
**Phân tích sự sụp đổ của Local Memory:**
Chính xác! Nếu dùng bộ nhớ cục bộ, hệ thống sẽ gãy ngay. Do Load Balancer chia tải Round-Robin, 1 user có thể gửi 100 request vào Server A, 100 vào Server B và 100 vào Server C. Do chúng không nói chuyện với nhau, hệ thống cho lọt tới 300 request/phút, phá vỡ hoàn toàn luật Rate Limit ban đầu.

**Giải pháp Kiến trúc sử dụng Redis Tập trung:**
Chúng ta đưa **Redis** vào làm một "Single Source of Truth" (Kho lưu trữ trạng thái chia sẻ):
1. **Dữ liệu tập trung:** Mọi request từ 3 Server A, B, C đều phải gọi vào cụm Redis để đọc/ghi số đếm chung.
2. **Tính nguyên tử (Atomicity):** Redis là hệ quản trị CSDL in-memory Single-Threaded. Nó đảm bảo các lệnh như `INCR` (Tăng biến đếm lên 1) diễn ra cực kỳ an toàn, loại bỏ hoàn toàn tình trạng Race Condition (Tranh chấp dữ liệu) giữa 3 Server.
3. **Hiệu năng:** Tốc độ phản hồi của Redis tính bằng mili-giây, cực kỳ phù hợp cho chốt chặn Rate Limiting.

---

### Lượt 3: Code Generation với CoT và Bẫy Ngoại Lệ (Fallback)

> **👤 Lập Trình Viên (Prompt 3):** 
> "Hãy đóng vai trò là Senior Java Developer. Áp dụng thuật toán Fixed Window cho đơn giản, viết mã nguồn Java Spring Boot sử dụng `StringRedisTemplate` để triển khai Rate Limiter phân tán theo giải pháp trên.
> Yêu cầu (CoT):
> 1. Trình bày suy luận từng bước logic (tạo key, tăng biến đếm, set thời gian hết hạn TTL).
> 2. Xử lý bẫy ngoại lệ (Fallback): Nếu máy chủ Redis đột ngột sập thì chức năng Rate Limit sẽ tê liệt, nhưng hệ thống lõi KHÔNG ĐƯỢC CHẾT. Hãy viết cơ chế Fallback cho phép các giao dịch vẫn được đi qua bình thường để bảo vệ trải nghiệm thanh toán.
> 3. Tích hợp `@Slf4j` để ghi log cảnh báo."

**🤖 AI Phản Hồi:**
**1. Suy luận từng bước (Chain-of-Thought):**
- **Bước 1 (Định hình Key):** Kết hợp chuỗi API Key và mốc thời gian phút hiện tại làm định danh duy nhất (VD: `rate_limit:user123:28800000`).
- **Bước 2 (Tăng số):** Dùng lệnh `increment()` của Redis để tăng dần bộ đếm.
- **Bước 3 (Quét rác TTL):** Ở lần gọi đầu tiên (lúc count = 1), gắn thời hạn sống `expire()` là 1 phút để Redis tự dọn dẹp Key sau khi qua phút mới, tránh tràn bộ nhớ.
- **Bước 4 (Chặn - 429):** Nếu biến đếm > 100, trả về `false` để chặn request.
- **Bước 5 (Fallback):** Bọc tất cả vào khối `try-catch`. Nếu Redis sập ném lỗi `RedisConnectionException`, ta hứng lỗi, log cảnh báo cấp độ cao, nhưng trả về `true` để không bóp nghẹt luồng thanh toán (Degraded Mode).

**2. Mã nguồn Java Spring Boot (Tối ưu hóa và an toàn):**

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Service;
import java.time.Duration;
import java.time.Instant;

@Slf4j
@Service
public class RedisRateLimiterService {

    private final StringRedisTemplate redisTemplate;
    private static final int MAX_REQUESTS_PER_MINUTE = 100;

    public RedisRateLimiterService(StringRedisTemplate redisTemplate) {
        this.redisTemplate = redisTemplate;
    }

    /**
     * Kiểm tra API Key có vi phạm quy tắc giới hạn Rate Limit hay không.
     * @param apiKey Mã định danh khách hàng
     * @return true nếu ĐƯỢC PHÉP ĐI TIẾP, false nếu BỊ CHẶN (HTTP 429)
     */
    public boolean isAllowed(String apiKey) {
        try {
            // Bước 1: Khởi tạo Redis Key theo cửa sổ phút cố định (Fixed Window)
            // Lấy thời gian epoch chia 60 để ra định danh phút hiện tại
            long currentMinute = Instant.now().getEpochSecond() / 60;
            String redisKey = "rate_limit:" + apiKey + ":" + currentMinute;

            // Bước 2: Tăng biến đếm nguyên tử một cách an toàn (INCR)
            Long currentCount = redisTemplate.opsForValue().increment(redisKey);

            // Bước 3: Gắn vòng đời (TTL) là 1 phút cho Key mới để dọn rác bộ nhớ
            if (currentCount != null && currentCount == 1L) {
                redisTemplate.expire(redisKey, Duration.ofMinutes(1));
            }

            // Bước 4: Kiểm tra ngắt mạch Rate Limit
            if (currentCount != null && currentCount > MAX_REQUESTS_PER_MINUTE) {
                log.warn("[RATE LIMIT] API Key [{}] đã vượt giới hạn ({} req/phút). Lệnh bị chặn!", apiKey, currentCount);
                return false; 
            }

            // Giao dịch hợp lệ
            return true; 

        } catch (Exception e) {
            // Bước 5: FALLBACK BẢO VỆ HỆ THỐNG
            // Khi Redis sập, ta hy sinh khiên chắn Rate Limit để bảo vệ luồng tiền chính.
            // Trả về TRUE để khách hàng vẫn giao dịch thanh toán được.
            log.error("[CRITICAL FALLBACK] Cụm Redis đang bảo trì/mất kết nối. Rate Limiter tạm thời bị vô hiệu hóa! Exception: {}", e.getMessage());
            return true; 
        }
    }
}
```
