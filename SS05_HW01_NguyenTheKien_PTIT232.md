# BÀI 1: Thực hành Tối ưu hóa Lưu trữ Giỏ hàng (What-if Scenario & Multiple Options)

## Phân tích bối cảnh

Giỏ hàng tạm thời có đặc thù đọc/ghi cực kỳ thường xuyên (mỗi lần thêm/bớt sản phẩm), nhưng dữ liệu lại có tính tạm thời — chỉ cần tồn tại cho đến khi khách thanh toán hoặc rời trang. Ghi trực tiếp vào SQL Database truyền thống gây nghẽn I/O do mỗi thao tác đều phải ghi xuống ổ đĩa. Bài toán này cần prompt đa chiều vì: (1) có nhiều phương án công nghệ cạnh tranh, (2) mỗi phương án có trade-off khác nhau, (3) cần dự phòng kịch bản sự cố (Redis crash). Một prompt đơn giản sẽ khiến AI chỉ đề xuất 1 giải pháp mà không phân tích rủi ro.

## Prompt tối ưu (5 thành phần)

> [Vai trò] Hãy đóng vai một System Architect chuyên thiết kế hệ thống thương mại điện tử quy mô lớn.
>
> [Mục tiêu] Giải quyết bài toán tối ưu lưu trữ giỏ hàng tạm thời cho hệ thống SpeedyCart đang bị nghẽn do ghi trực tiếp vào SQL Database.
>
> [Ngữ cảnh] Hệ thống Java Spring Boot 3.x, hàng nghìn người dùng đồng thời thêm/bớt sản phẩm trong giỏ hàng. Giỏ hàng có tính tạm thời nhưng không được mất dữ liệu khi sự cố.
>
> [Ràng buộc] Thực hiện tuần tự:
> 1. (Multiple Options) Đề xuất ít nhất 3 phương án lưu trữ: SQL Database, In-memory Redis Cache, Client-side Session/Cookie.
> 2. (Trade-offs) Lập bảng so sánh theo 4 tiêu chí: Tốc độ đọc/ghi, Tính đồng nhất dữ liệu, Khả năng chịu lỗi/mất mát dữ liệu, Độ phức tạp triển khai.
> 3. (What-if Scenario) Phân tích: "Nếu cụm Redis đột ngột crash hoặc mất điện, làm thế nào để giỏ hàng không biến mất?" — đề xuất cơ chế Persistence RDB/AOF kết hợp fallback ghi tạm xuống SQL.
> 4. (Implementation) Cung cấp đoạn mã cấu hình RedisTemplate bằng Java Spring Boot an toàn.
>
> [Định dạng] Bảng so sánh Markdown, phân tích What-if bằng văn bản, code Java trong code block có chú thích tiếng Việt.

## Minh chứng chạy thực tế

```
Prompt đã gửi: [Prompt tối ưu như trên]

Phản hồi từ AI:
```

### 1. Ba phương án lưu trữ giỏ hàng

- **Phương án 1 — SQL Database (MySQL/PostgreSQL):** Lưu giỏ hàng trực tiếp vào bảng `cart_items` trong CSDL quan hệ.
- **Phương án 2 — In-memory Redis Cache:** Lưu giỏ hàng dưới dạng key-value trong bộ nhớ RAM, key = userId, value = danh sách sản phẩm serialized.
- **Phương án 3 — Client-side Session/Cookie:** Lưu giỏ hàng trên trình duyệt của khách hàng, server không cần lưu trữ.

### 2. Bảng so sánh Trade-offs

| Tiêu chí | SQL Database | Redis Cache | Client-side Cookie |
|---|---|---|---|
| **Tốc độ đọc/ghi** | Chậm (I/O đĩa, query overhead) | Cực nhanh (in-memory, ~1ms) | Nhanh (không gọi server) |
| **Tính đồng nhất dữ liệu** | Cao (ACID transaction) | Trung bình (eventual consistency) | Thấp (dễ bị client sửa đổi) |
| **Khả năng chịu lỗi** | Cao (dữ liệu bền vững trên đĩa) | Rủi ro mất khi crash nếu không bật Persistence | Mất khi xóa cookie/đổi trình duyệt |
| **Độ phức tạp triển khai** | Thấp (đã có sẵn CSDL) | Trung bình (cần cài đặt Redis cluster) | Thấp (chỉ cần JS phía client) |

### 3. Phân tích What-if: Redis crash

**Kịch bản:** Cụm Redis đột ngột mất điện hoặc crash, toàn bộ dữ liệu in-memory bị xóa sạch.

**Giải pháp phòng vệ 2 lớp:**

- **Lớp 1 — Redis Persistence:** Bật cơ chế RDB (snapshot định kỳ) kết hợp AOF (ghi log mọi thao tác write). Cấu hình trong `redis.conf`:
  - `save 60 1000` — snapshot mỗi 60 giây nếu có 1000 thay đổi
  - `appendonly yes` — bật AOF ghi log liên tục
  - `appendfsync everysec` — đồng bộ AOF mỗi giây

- **Lớp 2 — Fallback ghi tạm SQL:** Khi phát hiện Redis không khả dụng (connection timeout), hệ thống tự động chuyển sang ghi giỏ hàng vào bảng `cart_backup` trong SQL Database. Khi Redis phục hồi, đồng bộ ngược dữ liệu từ SQL lên Redis rồi xóa bản backup.

### 4. Mã nguồn cấu hình RedisTemplate — Spring Boot

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.connection.lettuce.LettuceConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.StringRedisSerializer;

@Configuration
public class RedisConfig {

    // Cấu hình kết nối Redis — đọc host/port từ biến môi trường
    @Bean
    public RedisConnectionFactory redisConnectionFactory() {
        String host = System.getenv("REDIS_HOST") != null
                ? System.getenv("REDIS_HOST") : "localhost";
        int port = System.getenv("REDIS_PORT") != null
                ? Integer.parseInt(System.getenv("REDIS_PORT")) : 6379;
        return new LettuceConnectionFactory(host, port);
    }

    // Cấu hình RedisTemplate với serializer an toàn
    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory factory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(factory);

        // Key dùng String serializer
        template.setKeySerializer(new StringRedisSerializer());
        template.setHashKeySerializer(new StringRedisSerializer());

        // Value dùng JSON serializer — dễ debug và tương thích đa ngôn ngữ
        template.setValueSerializer(new GenericJackson2JsonRedisSerializer());
        template.setHashValueSerializer(new GenericJackson2JsonRedisSerializer());

        template.afterPropertiesSet();
        return template;
    }
}
```
