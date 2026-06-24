# SS06_HW05_DoKhacQuyen_PTIT207

## BÀI 5: Thực hành Thiết kế Hệ thống Hướng Sự kiện và Xử lý Đơn hàng (Creative/Advanced)

### 1. Ý đồ thiết kế quy trình 3 bước

Quy trình 3 bước được thiết kế để mô phỏng cách một kỹ sư thiết kế hệ thống tiếp cận bài toán event-driven bằng AI. Bước 1 chọn broker phù hợp và so sánh trade-off giữa Kafka và RabbitMQ để xác định nền tảng tin cậy cho OrderCompletedEvent. Bước 2 kiểm tra kịch bản sập dịch vụ email, từ đó thiết kế cơ chế idempotency với Redis để tránh gửi trùng và đảm bảo tính ổn định khi dịch vụ hồi phục. Bước 3 dịch hóa thiết kế thành mã nguồn thực tế bằng prompt CoT, tạo Kafka consumer Java Spring Boot kết hợp Redis, retry và DLQ.

### 2. Prompt bước 1: Tư vấn và lựa chọn Broker (Options & Trade-offs)

```
Bạn là một kỹ sư thiết kế hệ thống phân tán. Hãy tư vấn cho tôi chọn broker phù hợp để phân phối sự kiện `OrderCompletedEvent` cho các dịch vụ: gửi email xác nhận, cộng điểm thành viên và thông báo kho.

Yêu cầu:
- So sánh hai giải pháp: Apache Kafka và RabbitMQ.
- Lập bảng so sánh chi tiết về: hiệu năng, khả năng mở rộng (scalability) và độ tin cậy.
- Giải thích lý do nên chọn Kafka hoặc RabbitMQ trong kiến trúc event-driven của SpeedyCart.
```

### 3. Prompt bước 2: Phân tích kịch bản sập hệ thống (What-if Scenario)

```
Bạn là kiến trúc sư hệ thống. Giả định `Email Service` bị sập nguồn trong 3 tiếng.

Yêu cầu:
- Giải thích liệu tin nhắn trên broker có bị mất không nếu dùng Kafka hoặc RabbitMQ.
- Khi Email Service hoạt động lại, làm thế nào để đảm bảo nó chỉ tiêu thụ và gửi đúng 1 email cho mỗi đơn hàng (chống gửi trùng email - idempotency), tránh làm phiền khách hàng?
- Đề xuất giải pháp sử dụng Redis làm Idempotency Key Store.
- Mô tả cách thiết kế key, expiry và luồng xử lý để đảm bảo an toàn khi retry.
```

### 4. Prompt bước 3: Thiết kế Prompt sinh mã nguồn CoT (Code Generation with CoT)

```
Bạn là Senior Developer. Hãy dùng cấu trúc Chain-of-thought (CoT) để viết mã Java Spring Boot cho Kafka consumer xử lý `OrderCompletedEvent`.

Yêu cầu:
- Dùng `@KafkaListener` để lắng nghe topic `order-completed`.
- Tích hợp với Redis Template để kiểm tra idempotency trước khi gọi Email Service.
- Nếu event ID đã được xử lý, bỏ qua và ghi log INFO.
- Nếu chưa xử lý, gọi Email Service và lưu event ID vào Redis.
- Nếu gặp lỗi kết nối với Mail Server, retry tối đa 3 lần.
- Nếu vẫn thất bại sau 3 lần, chuyển thông điệp sang Dead Letter Queue (DLQ) và log ERROR.
- Dùng `@Slf4j` để ghi log chi tiết.
- Xuất ra code hoàn chỉnh của `OrderEventListener` và các cấu hình Redis cần thiết.
```

### 5. Minh chứng thực tế: log AI của cả 3 lượt chat

---

#### Bước 1: So sánh Broker

**AI Response log:**

1. Tổng quan

Apache Kafka và RabbitMQ đều là message broker phổ biến, nhưng phục vụ mục đích khác nhau:

- Kafka thiết kế cho luồng dữ liệu lớn, log-based và event streaming.
- RabbitMQ thiết kế cho message queue truyền thống với routing và consumer queue.

2. Bảng so sánh

| Tiêu chí               | Apache Kafka                                                          | RabbitMQ                                                                    |
| ---------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Hiệu năng              | Rất cao với throughput lớn, phù hợp hàng chục ngàn event/giây         | Tốt với throughput vừa phải, phù hợp xử lý message queue truyền thống       |
| Scalability            | Rất tốt, dễ scale bằng partition và broker cluster                    | Tốt nhưng phân mảnh queue và routing phức tạp hơn khi scale lớn             |
| Độ tin cậy             | Tin cậy với replication và commit log; consumer có thể read lại event | Tin cậy với ack/nack, nhưng phải cấu hình persistence và DLX cẩn thận       |
| Ordering               | Strong ordering theo partition                                        | Ordering chỉ đảm bảo trong từng queue và phụ thuộc vào consumer concurrency |
| Thông điệp thất bại    | Hỗ trợ DLQ, retry và read lại từ offset                               | Hỗ trợ DLX, nhưng quản lý retry phức tạp hơn                                |
| Phù hợp cho SpeedyCart | Rất phù hợp khi cần event-driven, nhiều consumer và replay event      | Phù hợp với workflow task-based và message delivery đơn giản                |

3. Kết luận

Với kiến trúc event-driven để đồng bộ email, loyalty và warehouse, Kafka là lựa chọn ưu tiên nếu cần mở rộng và độ trễ thấp. RabbitMQ vẫn là lựa chọn tốt nếu ứng dụng ưu tiên routing phức tạp và message queue truyền thống.

---

#### Bước 2: What-if Scenario và Redis Idempotency

**AI Response log:**

1. Tin nhắn trên broker có bị mất không?

- Nếu dùng Kafka: message được lưu vào log của topic và không bị mất nếu cấu hình `acks=all` và replication hoạt động. Email Service bị sập, message vẫn tồn trong broker để khi service hồi phục thì consumer có thể đọc lại từ offset chưa commit.
- Nếu dùng RabbitMQ: nếu queue và message được thiết lập `durable` và `persistent`, tin nhắn không bị mất. Tuy nhiên nếu consumer đã ack trước khi xử lý thì message sẽ mất.

2. Idempotency để tránh gửi trùng email

- Khi Email Service hồi phục, consumer có thể nhận lại cùng một `OrderCompletedEvent` nhiều lần do retry hoặc rebalance.
- Cần kiểm tra trước khi gửi email:
  - Tạo `idempotencyKey = "order-email:" + event.getOrderId()`.
  - Lưu key này vào Redis sau khi gửi email thành công.
  - Key nên có TTL hợp lý, ví dụ `30 ngày`, để bảo tồn lịch sử gửi email mà không làm đầy cache.

3. Luồng xử lý đề xuất

- Consumer nhận `OrderCompletedEvent`.
- Kiểm tra Redis: nếu key tồn tại, bỏ qua và log "Email already sent".
- Nếu key không tồn tại:
  - Gọi Email Service gửi email.
  - Nếu gửi thành công, ghi key vào Redis với TTL và commit message.
  - Nếu gửi thất bại, retry theo policy.
  - Nếu retry vẫn thất bại, đẩy message sang DLQ.

4. Thiết kế Redis Idempotency Key Store

- Key: `order-email:{orderId}`
- Value: `processed` hoặc `timestamp`
- TTL: 30 ngày (hoặc theo chính sách doanh nghiệp)
- Việc dùng Redis giúp lookup nhanh, tránh duplicate trong điều kiện consumer retry hoặc reprocessing.

---

#### Bước 3: Mã nguồn Java Kafka Consumer CoT

**AI Response log:**

1. Phân tích CoT

- Step 1: Nhận event từ Kafka topic `order-completed`.
- Step 2: Kiểm tra idempotency key trong Redis.
- Step 3: Nếu đã xử lý, log và return.
- Step 4: Nếu chưa xử lý, gọi Email Service.
- Step 5: Nếu gửi thành công, lưu key vào Redis và confirm sự kiện.
- Step 6: Nếu gửi thất bại, retry tối đa 3 lần, sau đó chuyển sang DLQ.

2. Mã nguồn `OrderEventListener`

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.core.ValueOperations;
import org.springframework.stereotype.Component;
import org.springframework.retry.annotation.Backoff;
import org.springframework.retry.annotation.Retryable;
import org.springframework.retry.annotation.Recover;
import org.springframework.retry.support.RetryTemplate;

import java.time.Duration;

@Slf4j
@Component
@RequiredArgsConstructor
public class OrderEventListener {

    private final RedisTemplate<String, String> redisTemplate;
    private final EmailService emailService;
    private final KafkaTemplate<String, OrderCompletedEvent> kafkaTemplate;

    private static final String IDEMPOTENCY_PREFIX = "order-email:";
    private static final Duration IDEMPOTENCY_TTL = Duration.ofDays(30);
    private static final String DLQ_TOPIC = "order-completed-dlq";

    @KafkaListener(topics = "order-completed", groupId = "email-service-group")
    public void listen(OrderCompletedEvent event) {
        String idempotencyKey = IDEMPOTENCY_PREFIX + event.getOrderId();
        ValueOperations<String, String> ops = redisTemplate.opsForValue();

        if (Boolean.TRUE.equals(redisTemplate.hasKey(idempotencyKey))) {
            log.info("Đã xử lý email cho orderId={}, bỏ qua event", event.getOrderId());
            return;
        }

        try {
            sendEmailWithRetry(event, idempotencyKey);
        } catch (MailSendException ex) {
            log.error("Gửi email thất bại sau retry cho orderId={}, chuyển sang DLQ", event.getOrderId(), ex);
            kafkaTemplate.send(DLQ_TOPIC, event.getOrderId(), event);
        }
    }

    @Retryable(
        value = { MailSendException.class },
        maxAttempts = 3,
        backoff = @Backoff(delay = 2000, multiplier = 2)
    )
    public void sendEmailWithRetry(OrderCompletedEvent event, String idempotencyKey) {
        log.info("Bắt đầu gửi email cho orderId={}", event.getOrderId());
        emailService.sendOrderConfirmation(event);
        redisTemplate.opsForValue().set(idempotencyKey, "processed", IDEMPOTENCY_TTL);
        log.info("Email đã gửi thành công cho orderId={}, lưu idempotencyKey vào Redis", event.getOrderId());
    }

    @Recover
    public void recover(MailSendException ex, OrderCompletedEvent event, String idempotencyKey) {
        throw ex;
    }
}
```

3. Cấu hình RedisTemplate

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.StringRedisSerializer;

@Configuration
public class RedisConfig {

    @Bean
    public RedisTemplate<String, String> redisTemplate(RedisConnectionFactory connectionFactory) {
        RedisTemplate<String, String> template = new RedisTemplate<>();
        template.setConnectionFactory(connectionFactory);
        template.setKeySerializer(new StringRedisSerializer());
        template.setValueSerializer(new StringRedisSerializer());
        template.afterPropertiesSet();
        return template;
    }
}
```

4. Giải thích chi tiết

- `@KafkaListener` nhận sự kiện từ topic.
- Trước khi xử lý, listener kiểm tra Redis xem event ID đã tồn tại chưa.
- Nếu đã xử lý, bỏ qua để tránh gửi trùng email.
- Nếu chưa, gọi `emailService.sendOrderConfirmation(event)`.
- Sau khi gửi thành công, lưu idempotency key với TTL 30 ngày.
- Nếu gửi thất bại, cơ chế `@Retryable` sẽ tự động retry 3 lần.
- Khi vẫn thất bại, message được chuyển sang DLQ để xử lý sau.

---

**Kết luận**

Quy trình 3 bước giúp từ việc chọn broker, xử lý kịch bản sập dịch vụ, đến hiện thực mã nguồn event-driven an toàn. Bài làm bao gồm prompt cho từng bước và log phản hồi AI trực tiếp với nội dung so sánh, giải pháp Redis idempotency, và mã Java Kafka Consumer hoàn chỉnh.
