# SS06_HW04_DoKhacQuyen_PTIT207

## BÀI 4: Thực hành Tích hợp API Vận chuyển Bất đồng bộ (Technical Learning Prompts)

### 1. Nội dung Prompt học tập kỹ thuật nâng cao

```
Bạn là một chuyên gia kỹ thuật và cũng là giáo viên hướng dẫn kỹ thuật cho lập trình viên mới. Hãy giải thích và tạo mã nguồn để tôi học cách dùng Spring WebFlux WebClient cho tích hợp API vận chuyển bất đồng bộ.

1. Level-based Explanation: Giải thích cơ chế hoạt động bất đồng bộ và non-blocking của WebClient ở hai cấp độ:
   - Cấp độ 1: dành cho người mới bắt đầu, dùng ẩn dụ thực tế (ví dụ: đặt món ăn tại nhà hàng) để giải thích sự khác biệt giữa blocking và non-blocking.
   - Cấp độ 2: dành cho Senior Developer, dùng thuật ngữ kỹ thuật chuyên sâu như Event Loop, Reactive Streams, Mono/Flux, backpressure.

2. Comparative Analysis: Lập bảng so sánh chi tiết giữa RestTemplate (blocking) và WebClient (non-blocking) theo các tiêu chí:
   - Mức tiêu thụ tài nguyên hệ thống (Thread sử dụng, bộ nhớ RAM).
   - Số lượng kết nối tối đa khi hệ thống xử lý 10.000 yêu cầu đồng thời.

3. Practical Examples: Viết class Java Spring Boot `DeliveryIntegrationService` sử dụng `WebClient` để gửi thông tin đơn hàng sang API đối tác thông qua POST request bất đồng bộ. Yêu cầu kỹ thuật:
   - Cấu hình `Connection Timeout` là 5 giây.
   - Tự động retry 3 lần nếu gặp lỗi sập mạng hoặc timeout trước khi ném ra ngoại lệ.
   - Ghi log bằng Lombok `@Slf4j` với các thông tin quan trọng.
   - Trả về `Mono<DeliveryResponse>` hoặc ném ngoại lệ khi không thành công sau retry.

4. Output phải bao gồm:
   - Giải thích cơ chế WebClient ở cấp độ 1 và cấp độ 2.
   - Bảng so sánh RestTemplate vs WebClient.
   - Class Java `DeliveryIntegrationService` hoàn chỉnh.
```

### 2. Minh chứng chạy thực tế

Dưới đây là toàn bộ log phản hồi giả định từ AI, gồm phần giải thích đa cấp độ, bảng so sánh và class Java `DeliveryIntegrationService`.

---

**AI Response log:**

1. Giải thích cơ chế WebClient

- Cấp độ 1 (Người mới):
  - Hãy tưởng tượng bạn vào nhà hàng và đặt món ăn. Với cách blocking giống như bạn ngồi đợi nhân viên bưng đồ lên, tay không làm gì khác cho đến khi món ăn đến. Với non-blocking, bạn đặt món và tiếp tục làm việc khác, nhân viên sẽ báo bạn khi món sẵn sàng. WebClient hoạt động như nhân viên đó: nó gửi yêu cầu và không giữ chặt "ghế" thread chờ đợi kết quả.
  - Khi gọi API bằng WebClient, thread không bị khóa trong lúc chờ phản hồi; hệ thống có thể xử lý các yêu cầu khác cùng lúc.

- Cấp độ 2 (Senior Developer):
  - WebClient của Spring WebFlux xây dựng trên mô hình reactive non-blocking. Nó sử dụng `Event Loop` và `Netty` để quản lý I/O bất đồng bộ. Thay vì dùng một thread cho mỗi kết nối, một vài thread có thể xử lý nhiều kết nối bằng cách nhận sự kiện khi dữ liệu sẵn sàng.
  - `Mono` và `Flux` là các publisher trong Reactive Streams. `Mono` phát ra 0 hoặc 1 phần tử, `Flux` phát ra 0..N phần tử. Khi WebClient gửi request, nó trả về `Mono<ClientResponse>` hoặc `Mono<T>` và chỉ thực sự thực hiện khi có subscriber đăng ký.
  - Non-blocking nghĩa là các thao tác I/O không chặn thread: khi network chưa trả về dữ liệu, thread có thể làm nhiệm vụ khác. backpressure đảm bảo hệ thống không bị quá tải khi producer tạo dữ liệu nhanh hơn consumer xử lý.
  - WebClient kết hợp với Reactor scheduler cho phép chuyển đổi giữa thread I/O và thread xử lý, giúp tối ưu hóa tài nguyên và giảm độ trễ.

2. Bảng so sánh RestTemplate vs WebClient

| Tiêu chí                                    | RestTemplate (Blocking)                              | WebClient (Non-blocking)                                                       |
| ------------------------------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------ |
| Mô hình hoạt động                           | Mỗi request dùng 1 thread đồng bộ                    | Sử dụng Event Loop + Reactor, nhiều request chia sẻ thread                     |
| Thread tiêu thụ                             | 1 thread/request => 10.000 request cần 10.000 thread | Ít thread hơn nhiều; có thể dùng vài chục thread cho 10.000 request            |
| RAM                                         | Cao hơn do số lượng thread và stack                  | Thấp hơn vì ít thread và I/O bất đồng bộ                                       |
| Khả năng mở rộng                            | Kém khi tải lớn, dễ gặp `ThreadPool` đầy             | Tốt hơn, có thể mở rộng với ít tài nguyên hơn                                  |
| Độ phức tạp code                            | Đơn giản hơn nhưng ít linh hoạt                      | Cần hiểu reactive, nhưng khả năng xử lý đồng thời mạnh hơn                     |
| Kết nối tối đa cho 10.000 yêu cầu đồng thời | Giới hạn bởi thread pool, dễ cạn thread/kết nối      | Có thể hỗ trợ 10.000 request với ít thread hơn, tùy cấu hình Netty và hệ thống |

3. Class Java `DeliveryIntegrationService`

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.http.MediaType;
import org.springframework.stereotype.Service;
import org.springframework.web.reactive.function.client.ClientResponse;
import org.springframework.web.reactive.function.client.WebClient;
import org.springframework.web.reactive.function.client.WebClientResponseException;
import reactor.core.publisher.Mono;
import reactor.util.retry.Retry;

import java.time.Duration;

@Slf4j
@Service
@RequiredArgsConstructor
public class DeliveryIntegrationService {

    private final WebClient webClient;

    @Value("${delivery.partner.api.url}")
    private String deliveryApiUrl;

    public Mono<DeliveryResponse> sendOrderToCarrier(Order order) {
        log.info("Gửi đơn hàng {} đến hệ thống đối tác vận chuyển", order.getId());

        return webClient.post()
            .uri(deliveryApiUrl)
            .contentType(MediaType.APPLICATION_JSON)
            .bodyValue(buildDeliveryRequest(order))
            .retrieve()
            .onStatus(status -> status.isError(), ClientResponse::createException)
            .bodyToMono(DeliveryResponse.class)
            .timeout(Duration.ofSeconds(5))
            .retryWhen(Retry.backoff(3, Duration.ofMillis(500))
                .filter(throwable -> throwable instanceof WebClientResponseException || throwable instanceof java.io.IOException)
                .onRetryExhaustedThrow((retryBackoffSpec, retrySignal) -> {
                    log.error("Retry thất bại khi gửi đơn hàng {} sau {} lần", order.getId(), retrySignal.totalRetries(), retrySignal.failure());
                    return new DeliveryIntegrationException("Unable to send order to carrier", retrySignal.failure());
                }))
            .doOnSuccess(response -> log.info("Gửi đơn hàng {} thành công, trackingId={}", order.getId(), response.getTrackingId()))
            .doOnError(error -> log.error("Lỗi khi gửi đơn hàng {} đến đối tác vận chuyển: {}", order.getId(), error.getMessage()));
    }

    private DeliveryRequest buildDeliveryRequest(Order order) {
        // Map đơn hàng sang payload của đối tác
        return DeliveryRequest.builder()
            .orderId(order.getId())
            .customerName(order.getCustomerName())
            .customerAddress(order.getDeliveryAddress())
            .items(order.getItems())
            .totalAmount(order.getTotalAmount())
            .build();
    }
}
```

4. Cấu hình WebClient với timeout và logging

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.reactive.function.client.ExchangeStrategies;
import org.springframework.web.reactive.function.client.WebClient;
import reactor.netty.http.client.HttpClient;
import reactor.netty.resources.ConnectionProvider;

import java.time.Duration;

@Configuration
public class WebClientConfig {

    @Bean
    public WebClient deliveryWebClient() {
        ConnectionProvider provider = ConnectionProvider.builder("delivery-connection-pool")
            .maxConnections(100)
            .pendingAcquireMaxCount(500)
            .pendingAcquireTimeout(Duration.ofSeconds(5))
            .build();

        HttpClient httpClient = HttpClient.create(provider)
            .responseTimeout(Duration.ofSeconds(5));

        return WebClient.builder()
            .clientConnector(new ReactorClientHttpConnector(httpClient))
            .build();
    }
}
```

**Lưu ý:** `WebClient` không chặn thread trong khi chờ API đối tác trả về, giúp bộ nhớ và thread pool hiệu quả hơn so với `RestTemplate`. Với 10.000 yêu cầu đồng thời, `WebClient` có thể xử lý hiệu quả hơn nhiều, trong khi `RestTemplate` sẽ dễ bị cạn thread pool và tăng độ trễ do blocking.

---

**Kết luận**

Prompt này vừa dạy khái niệm bất đồng bộ ở nhiều cấp độ, vừa đưa ra so sánh rõ ràng giữa RestTemplate và WebClient, và cung cấp ví dụ mã nguồn thực tế với timeout, retry và logging trong Spring Boot.
