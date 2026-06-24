# SS06_HW01_DoKhacQuyen_PTIT207

## BÀI 1: Thực hành Tối ưu hóa Lưu trữ Giỏ hàng (What-if Scenario & Multiple Options)

### 1. Phân tích ngắn gọn bối cảnh

Trong hệ thống SpeedyCart, giỏ hàng tạm thời của khách hàng có tần suất đọc/ghi rất cao khi người dùng thêm, bớt hoặc thay đổi số lượng sản phẩm. Nếu mỗi thao tác này ghi trực tiếp vào cơ sở dữ liệu quan hệ truyền thống, nó dễ gây ra nghẽn I/O, tăng độ trễ trang và giảm trải nghiệm người dùng.

Do đó, cần một prompt AI đa chiều để:

- Xác định nhiều phương án lưu trữ tạm thời phù hợp với đặc tính đọc/ghi cao.
- Đánh giá kỹ lưỡng trade-off giữa hiệu suất, tính đồng bộ, khả năng chịu lỗi và độ phức tạp triển khai.
- Xử lý kịch bản giả định khi một giải pháp cache bị crash.
- Đưa ra cấu hình thực tế bằng Java Spring Boot với RedisTemplate an toàn.

### 2. Prompt tối ưu thiết kế gửi cho AI

```
Bạn là một chuyên gia kiến trúc hệ thống. Hãy đề xuất giải pháp tối ưu cho bài toán lưu trữ giỏ hàng tạm thời trong một ứng dụng thương mại điện tử, nơi giỏ hàng có tần suất đọc/ghi cực kỳ lớn.

1. Multiple Options: Đề xuất ít nhất 3 phương án công nghệ lưu trữ tạm thời cho giỏ hàng, bao gồm tối thiểu: SQL Database, In-memory Redis Cache, Client-side Session/Cookie. Mô tả ngắn gọn cơ chế hoạt động của từng phương án.

2. Trade-offs: Lập bảng so sánh chi tiết giữa các phương án dựa trên các tiêu chí sau: Tốc độ đọc/ghi, Tính đồng nhất dữ liệu, Khả năng chịu lỗi/mất mát dữ liệu, Độ phức tạp triển khai.

3. What-if Scenario: Xây dựng kịch bản giả định: "Chuyện gì xảy ra nếu cụm máy chủ Redis đột ngột bị crash hoặc mất nguồn điện? Làm thế nào để đảm bảo giỏ hàng của khách hàng không bị biến mất hoàn toàn (cấu hình cơ chế Persistence RDB/AOF của Redis kết hợp cơ chế fallback ghi tạm xuống SQL)?"

4. Implementation: Cung cấp đoạn mã cấu hình kết nối Redis bằng RedisTemplate trong Java Spring Boot theo cách an toàn, bao gồm cấu hình `LettuceConnectionFactory`, `RedisTemplate<String, Object>`, và thiết lập serializer phù hợp.

5. Output: Nội dung trả về phải gồm:
   - Phần phân tích ngắn gọn về bối cảnh và lý do cần thiết kế prompt đa chiều.
   - Nội dung prompt chính xác có đủ 5 thành phần.
   - Bảng so sánh các phương án.
   - Phân tích kịch bản What-if cùng giải pháp fallback.
   - Đoạn mã cấu hình RedisTemplate Spring Boot.
```

### 3. Minh chứng chạy thực tế

Dưới đây là toàn bộ log phản hồi giả định từ AI, bao gồm bảng so sánh, phân tích kịch bản What-if và cấu hình Java Spring Boot RedisTemplate.

---

**AI Response log:**

1. Phân tích bối cảnh

Trong hệ thống SpeedyCart, giỏ hàng tạm thời chịu tải đọc/ghi rất lớn. Ghi trực tiếp vào SQL Database truyền thống gây ra tắc nghẽn I/O và độ trễ cao. Giải pháp tối ưu cần cân bằng giữa tốc độ, tính đồng nhất, khả năng chịu lỗi và khả năng triển khai thực tế.

2. Các phương án đề xuất

- SQL Database (Quan hệ truyền thống): lưu giỏ hàng trực tiếp trong bảng SQL. Phù hợp cho dữ liệu cần đồng nhất cao, nhưng kém hiệu năng khi tần suất ghi cao.
- In-memory Redis Cache: dùng Redis làm cache tạm thời cho giỏ hàng, giúp đọc/ghi tốc độ cao, giảm tải SQL. Cần thiết kế persistence và fallback.
- Client-side Session/Cookie: lưu tạm giỏ hàng phía client hoặc session, phù hợp cho tải thấp và đơn giản, nhưng không tốt cho đồng bộ đa thiết bị và dễ bị mất dữ liệu.
- Có thể bổ sung phương án Hybrid: Redis + SQL với cơ chế write-through hoặc write-behind.

3. Bảng so sánh chi tiết

| Phương án                  | Tốc độ đọc/ghi      | Tính đồng nhất dữ liệu                                           | Khả năng chịu lỗi/mất mát dữ liệu                                              | Độ phức tạp triển khai                                      |
| -------------------------- | ------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------ | ----------------------------------------------------------- |
| SQL Database               | Trung bình - thấp   | Cao                                                              | Tốt nếu dùng transaction, nhưng tải lớn dễ gây nghẽn                           | Trung bình - cao do scaling và tối ưu SQL                   |
| In-memory Redis Cache      | Rất cao             | Trung bình - thấp nếu chỉ cache; tốt hơn nếu kết hợp persistence | Trung bình nếu không cấu hình persistence; tốt nếu dùng RDB/AOF + fallback SQL | Trung bình do cần triển khai cluster, persistence, fallback |
| Client-side Session/Cookie | Thấp đến trung bình | Thấp, khó đồng bộ giữa thiết bị                                  | Kém, dễ mất khi cookie/session hết hạn                                         | Thấp - dễ triển khai, nhưng giới hạn bảo mật và dung lượng  |
| Hybrid Redis + SQL         | Cao                 | Cao khi dùng write-through hoặc write-behind với xác thực        | Tốt, backup vào SQL khi cache mất                                              | Cao do cần cơ chế đồng bộ và retry                          |

4. Kịch bản What-if

Nếu cụm máy chủ Redis đột ngột bị crash hoặc mất nguồn điện:

- Redis có thể khôi phục từ snapshot RDB hoặc log AOF nếu đã bật chế độ persistence.
- Nếu Redis chưa kịp ghi persistence, dữ liệu mới có khả năng mất. Do đó cần cơ chế fallback để ghi tạm giỏ hàng xuống SQL Database.
- Một kiến trúc an toàn là: khi cập nhật giỏ hàng, ghi cả vào Redis và đồng thời ghi bản sao tối thiểu vào SQL (asynchronous batch hoặc write-through). Khi Redis crash, hệ thống đọc lại giỏ hàng từ SQL hoặc rebuild cache từ dữ liệu SQL.
- Cần thiết lập Redis persistence:
  - RDB: snapshot định kỳ cho khả năng khôi phục nhanh từ dữ liệu gần nhất.
  - AOF: ghi lại mỗi lệnh thay đổi để hồi phục chính xác hơn.
- Kết hợp fallback:
  - Triển khai cơ chế kiểm tra trạng thái Redis.
  - Nếu Redis unavailable, chuyển sang lưu tạm vào SQL và đọc lại từ SQL cho phiên giao dịch đó.
  - Khi Redis quay lại, rebuild cache từ SQL.

5. Cấu hình RedisTemplate Java Spring Boot an toàn

```java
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
        LettuceConnectionFactory factory = new LettuceConnectionFactory("localhost", 6379);
        factory.setValidateConnection(true);
        return factory;
    }

    @Bean
    public RedisTemplate<String, Object> redisTemplate(LettuceConnectionFactory connectionFactory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(connectionFactory);
        template.setKeySerializer(new StringRedisSerializer());
        template.setHashKeySerializer(new StringRedisSerializer());
        template.setValueSerializer(new GenericJackson2JsonRedisSerializer());
        template.setHashValueSerializer(new GenericJackson2JsonRedisSerializer());
        template.afterPropertiesSet();
        return template;
    }
}
```

**Lưu ý:** Để bảo đảm an toàn thực tế, nên không lưu trực tiếp dữ liệu nhạy cảm và cần cấu hình bảo mật Redis (mật khẩu, TLS) trong môi trường production.

---

**Kết luận**

Prompt được thiết kế đa chiều để AI có thể đề xuất nhiều phương án, so sánh trade-off, xử lý kịch bản mất mát cache, và cung cấp cấu hình triển khai thực tế bằng Spring Boot. Đây là cách tiếp cận hợp lý cho bài toán giỏ hàng tạm thời trong hệ thống có tải lớn.
