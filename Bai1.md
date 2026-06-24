# BÀI 1: Tối ưu hóa lưu trữ giỏ hàng

## 1. Phân tích ngắn gọn bối cảnh

Giỏ hàng tạm thời của SpeedyCart có tần suất đọc/ghi rất lớn vì người dùng liên tục thêm, xóa hoặc thay đổi số lượng sản phẩm. Nếu mọi thao tác đều ghi trực tiếp vào SQL Database, hệ thống dễ bị nghẽn, tăng độ trễ và khó mở rộng. Vì vậy, cần thiết kế prompt yêu cầu AI phân tích nhiều phương án, so sánh ưu nhược điểm, xử lý tình huống Redis bị lỗi và đưa ra cấu hình triển khai thực tế.

---

## 2. Prompt tối ưu

```text
Bạn hãy đóng vai trò là System Architect có kinh nghiệm thiết kế hệ thống thương mại điện tử.

Bối cảnh: SpeedyCart đang lưu giỏ hàng tạm thời trực tiếp vào SQL Database. Do người dùng thường xuyên thêm, xóa, thay đổi số lượng sản phẩm nên hệ thống bị nghẽn và tăng độ trễ.

Mục tiêu: Hãy đề xuất giải pháp lưu trữ tối ưu cho giỏ hàng tạm thời.

Yêu cầu:
1. Đề xuất ít nhất 3 phương án lưu trữ, gồm SQL Database, Redis Cache, Client-side Session/Cookie hoặc Hybrid Redis + SQL.
2. Lập bảng so sánh theo các tiêu chí:
   - Tốc độ đọc/ghi
   - Tính đồng nhất dữ liệu
   - Khả năng chịu lỗi/mất dữ liệu
   - Độ phức tạp triển khai
3. Phân tích tình huống What-if:
   Nếu Redis bị crash hoặc mất nguồn điện thì giỏ hàng có bị mất không? Cách giảm rủi ro bằng Redis Persistence RDB/AOF và fallback ghi tạm xuống SQL là gì?
4. Đưa ra khuyến nghị kiến trúc phù hợp nhất cho SpeedyCart.
5. Cung cấp mã cấu hình RedisTemplate Java Spring Boot an toàn.

Định dạng trả lời:
- Viết bằng tiếng Việt.
- Ngắn gọn, rõ ý.
- Có bảng so sánh.
- Có phần What-if riêng.
- Có code Java Spring Boot.
```

---

## 3. Minh chứng log phản hồi AI

````text
# 1. Phân tích vấn đề

Giỏ hàng tạm thời là dữ liệu có tần suất đọc/ghi cao. Nếu ghi trực tiếp mọi thay đổi vào SQL Database, hệ thống sẽ bị tăng tải, tăng độ trễ và khó mở rộng. Nên dùng lớp lưu trữ nhanh hơn như Redis để giảm tải cho SQL.

# 2. Các phương án lưu trữ

## Phương án 1: SQL Database
- Ưu điểm: Dữ liệu bền vững, dễ backup, tính đồng nhất cao.
- Nhược điểm: Tốc độ chậm hơn Redis, dễ nghẽn khi traffic cao.

## Phương án 2: Redis Cache
- Ưu điểm: Đọc/ghi rất nhanh, phù hợp dữ liệu tạm thời, giảm tải SQL.
- Nhược điểm: Có thể mất dữ liệu nếu Redis crash mà không bật persistence.

## Phương án 3: Client-side Session/Cookie
- Ưu điểm: Giảm tải server, đơn giản.
- Nhược điểm: Khó đồng bộ nhiều thiết bị, giới hạn dung lượng, dễ bị sửa nếu không bảo vệ.

## Phương án 4: Hybrid Redis + SQL
- Ưu điểm: Redis xử lý nhanh, SQL dùng làm fallback khi Redis lỗi.
- Nhược điểm: Triển khai phức tạp hơn.

# 3. Bảng so sánh

| Phương án | Tốc độ đọc/ghi | Đồng nhất dữ liệu | Chịu lỗi/mất dữ liệu | Độ phức tạp |
|---|---|---|---|---|
| SQL Database | Trung bình | Cao | Cao | Thấp |
| Redis Cache | Rất cao | Trung bình | Trung bình nếu chưa bật persistence | Trung bình |
| Client-side Cookie/Session | Cao | Thấp | Thấp | Thấp |
| Hybrid Redis + SQL | Cao | Cao | Cao | Cao |

# 4. What-if: Redis crash hoặc mất nguồn

Nếu Redis bị crash, dữ liệu giỏ hàng có thể mất nếu chỉ lưu trong RAM. Để giảm rủi ro, cần bật Redis Persistence.

Cấu hình gợi ý:

```conf
appendonly yes
appendfsync everysec
save 300 10
save 60 1000
````

Ý nghĩa:

* AOF ghi log thao tác Redis, giúp phục hồi dữ liệu khi Redis khởi động lại.
* RDB tạo snapshot định kỳ.
* appendfsync everysec giúp giảm rủi ro mất dữ liệu gần thời điểm crash.

Ngoài ra, nên có fallback:

* Khi Redis hoạt động: ghi giỏ hàng vào Redis.
* Khi Redis lỗi: ghi tạm vào SQL fallback table.
* Khi Redis phục hồi: đồng bộ lại dữ liệu từ SQL sang Redis.

# 5. Khuyến nghị

SpeedyCart nên dùng mô hình Hybrid Redis + SQL:

* Redis lưu giỏ hàng tạm thời để đọc/ghi nhanh.
* SQL lưu fallback khi Redis lỗi.
* Bật Redis AOF/RDB để giảm mất dữ liệu.
* Khi checkout, đơn hàng chính thức phải ghi vào SQL Database.

# 6. Mã cấu hình RedisTemplate Java Spring Boot

```java
package com.speedycart.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.lettuce.LettuceConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.StringRedisSerializer;

@Configuration
public class RedisConfig {

    @Bean
    public LettuceConnectionFactory redisConnectionFactory() {
        return new LettuceConnectionFactory("localhost", 6379);
    }

    @Bean
    public RedisTemplate<String, Object> redisTemplate(
            LettuceConnectionFactory connectionFactory) {

        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(connectionFactory);

        template.setKeySerializer(new StringRedisSerializer());
        template.setHashKeySerializer(new StringRedisSerializer());

        GenericJackson2JsonRedisSerializer jsonSerializer =
                new GenericJackson2JsonRedisSerializer();

        template.setValueSerializer(jsonSerializer);
        template.setHashValueSerializer(jsonSerializer);

        template.afterPropertiesSet();
        return template;
    }
}
```

# 7. Kết luận

Giải pháp phù hợp nhất là dùng Redis để tăng tốc đọc/ghi giỏ hàng, kết hợp Redis Persistence RDB/AOF và fallback xuống SQL để tránh mất dữ liệu khi Redis gặp sự cố.

```
```
