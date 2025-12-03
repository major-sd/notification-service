# Notification Service

## Overview

The **Notification Service** handles all notification operations in the Food Ordering System. It listens to payment result events from RabbitMQ and sends email notifications to users about their order status using Gmail SMTP.

## Technology Stack

- **Java**: 17
- **Spring Boot**: 3.2.0
- **Spring Data JPA**: Database operations
- **Spring AMQP**: RabbitMQ integration
- **Spring Mail**: Email sending (Gmail SMTP)
- **WebClient**: Inter-service communication
- **MySQL**: Database (notification_db)
- **RabbitMQ**: Event-driven messaging
- **Lombok**: Boilerplate code reduction
- **Springdoc OpenAPI**: API documentation (Swagger)

## Port

- **Service Port**: 8085
- **Database Port**: 33065 (MySQL)

## Database

- **Database Name**: `notification_db`
- **Tables**:
  - `notifications` - Notification records

### Notification Schema
```sql
- id (Long, Primary Key)
- user_id (Long)
- order_id (Long)
- type (Enum: ORDER_CONFIRMED, ORDER_FAILED, ORDER_CANCELLED)
- message (String)
- email_sent (Boolean)
- email_address (String)
- sent_at (Timestamp)
- created_at (Timestamp)
```

## API Endpoints

### Swagger Documentation
- **Swagger UI**: http://localhost:8085/swagger-ui/index.html
- **OpenAPI Spec**: http://localhost:8085/v3/api-docs

### Notification Endpoints

#### Get User Notifications
```http
GET /notifications/user/{userId}
Authorization: Bearer {jwt-token}
```

**Response**:
```json
[
  {
    "id": 1,
    "userId": 1,
    "orderId": 1,
    "type": "ORDER_CONFIRMED",
    "message": "Your order #1 has been confirmed! Total: ₹899.97",
    "emailSent": true,
    "emailAddress": "user@example.com",
    "sentAt": "2025-12-03T10:00:05",
    "createdAt": "2025-12-03T10:00:04"
  }
]
```

#### Get Notification by ID
```http
GET /notifications/{id}
Authorization: Bearer {jwt-token}
```

#### Get All Notifications (Admin)
```http
GET /notifications
Authorization: Bearer {jwt-token} (ADMIN role)
```

#### Resend Notification Email
```http
POST /notifications/{id}/resend
Authorization: Bearer {jwt-token}
```

## Email Notification System

### Gmail SMTP Configuration

The service uses Gmail SMTP to send real emails. Configuration required:

```properties
# Email Configuration
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=your-email@gmail.com
spring.mail.password=your-app-password
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

### Setting Up Gmail App Password

1. Go to Google Account Settings
2. Enable 2-Factor Authentication
3. Generate App Password:
   - Go to Security → 2-Step Verification → App Passwords
   - Select "Mail" and your device
   - Copy the generated 16-character password
4. Use this password in `spring.mail.password`

### Email Templates

#### Order Confirmed Email
```
Subject: Order Confirmed - Order #123

Dear [User Name],

Great news! Your order has been confirmed.

Order Details:
- Order ID: #123
- Restaurant: Pizza Palace
- Total Amount: ₹899.97
- Payment Method: CARD
- Transaction ID: txn-a1b2c3d4

Your delicious food is being prepared!

Thank you for ordering with us.

Best regards,
Food Ordering System
```

#### Order Failed Email
```
Subject: Order Payment Failed - Order #123

Dear [User Name],

Unfortunately, your order payment could not be processed.

Order Details:
- Order ID: #123
- Restaurant: Pizza Palace
- Amount: ₹899.97
- Reason: Insufficient funds

Please try placing your order again or use a different payment method.

Best regards,
Food Ordering System
```

## Event-Driven Architecture

### Consumed Events

#### PaymentResultEvent
Consumed from: `payment-result-queue` (bound to `payments-exchange`)

```json
{
  "orderId": 1,
  "userId": 1,
  "success": true,
  "transactionId": "txn-a1b2c3d4-e5f6-7890",
  "amount": 899.97,
  "paymentMethod": "CARD",
  "timestamp": "2025-12-03T10:00:03"
}
```

**Action**: 
1. Fetch user details from Auth Service
2. Fetch order details from Order Service
3. Fetch restaurant details from Restaurant Service
4. Create notification record
5. Send email to user
6. Update notification status

### Published Events
- None (Notification Service is a consumer only)

## Notification Processing Flow

1. **Receive Event**: Listen to `payment-result-queue`
2. **Fetch User Info**: GET `/api/users/{userId}` from Auth Service
3. **Fetch Order Info**: GET `/orders/{orderId}` from Order Service
4. **Fetch Restaurant Info**: GET `/restaurants/{restaurantId}` from Restaurant Service
5. **Create Notification**: Save notification record in database
6. **Compose Email**: Build email content with all details
7. **Send Email**: Send via Gmail SMTP
8. **Update Status**: Mark email as sent

## Configuration

### application.properties

```properties
# Server Configuration
server.port=8085

# Database Configuration
spring.datasource.url=jdbc:mysql://mysql_notification:3306/notification_db
spring.datasource.username=root
spring.datasource.password=root
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

# RabbitMQ Configuration
spring.rabbitmq.host=rabbitmq
spring.rabbitmq.port=5672
spring.rabbitmq.username=guest
spring.rabbitmq.password=guest

# RabbitMQ Queue
rabbitmq.queue.payment-result=payment-result-queue

# Email Configuration (Gmail SMTP)
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=${GMAIL_USERNAME:your-email@gmail.com}
spring.mail.password=${GMAIL_APP_PASSWORD:your-app-password}
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
spring.mail.properties.mail.smtp.starttls.required=true
spring.mail.properties.mail.smtp.connectiontimeout=5000
spring.mail.properties.mail.smtp.timeout=5000
spring.mail.properties.mail.smtp.writetimeout=5000

# Service URLs (for WebClient)
service.auth.url=http://auth-service:8081
service.order.url=http://order-service:8083
service.restaurant.url=http://restaurant-service:8082

# Application Name
spring.application.name=notification-service
```

## Building the Service

### Prerequisites
- Java 17+
- Maven 3.6+
- Gmail account with App Password

### Build Commands

```bash
# Build the service
mvn clean package

# Skip tests
mvn clean package -DskipTests

# Run locally
mvn spring-boot:run
```

## Docker

### Dockerfile
```dockerfile
FROM openjdk:17-jdk-slim
WORKDIR /app
COPY target/*.jar app.jar
EXPOSE 8085
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Build Docker Image
```bash
docker build -t notification-service:latest .
```

### Run with Docker Compose
```bash
# Set environment variables first
export GMAIL_USERNAME=your-email@gmail.com
export GMAIL_APP_PASSWORD=your-app-password

# From project root
docker-compose up notification-service
```

## Dependencies

Key dependencies include:
- `spring-boot-starter-web` - REST API support
- `spring-boot-starter-data-jpa` - Database operations
- `spring-boot-starter-amqp` - RabbitMQ integration
- `spring-boot-starter-mail` - Email sending
- `spring-boot-starter-webflux` - WebClient for inter-service calls
- `spring-boot-starter-actuator` - Health checks and metrics
- `spring-boot-starter-security` - JWT authentication
- `mysql-connector-j` - MySQL driver
- `lombok` - Code generation
- `springdoc-openapi-starter-webmvc-ui` - Swagger documentation

## Project Structure

```
notification-service/
├── src/main/java/com/foodorder/notification/
│   ├── controller/
│   │   └── NotificationController.java
│   ├── service/
│   │   ├── NotificationService.java
│   │   └── EmailService.java
│   ├── repository/
│   │   └── NotificationRepository.java
│   ├── model/
│   │   ├── Notification.java
│   │   └── NotificationType.java
│   ├── dto/
│   │   ├── NotificationResponse.java
│   │   ├── UserDTO.java
│   │   ├── OrderDTO.java
│   │   └── RestaurantDTO.java
│   ├── event/
│   │   └── PaymentResultEvent.java
│   ├── messaging/
│   │   └── PaymentEventListener.java
│   ├── client/
│   │   ├── AuthServiceClient.java
│   │   ├── OrderServiceClient.java
│   │   └── RestaurantServiceClient.java
│   ├── config/
│   │   ├── RabbitMQConfig.java
│   │   ├── WebClientConfig.java
│   │   ├── EmailConfig.java
│   │   ├── SecurityConfig.java
│   │   └── SwaggerConfig.java
│   └── NotificationServiceApplication.java
├── src/main/resources/
│   ├── application.properties
│   └── templates/
│       ├── order-confirmed.html
│       └── order-failed.html
├── Dockerfile
├── pom.xml
└── README.md
```

## Inter-Service Communication

### Synchronous (REST via WebClient)

#### Outbound Calls
1. **Auth Service** → GET `/api/users/{userId}`
   - Purpose: Fetch user details (name, email)
   
2. **Order Service** → GET `/orders/{orderId}`
   - Purpose: Fetch order details (amount, items)
   
3. **Restaurant Service** → GET `/restaurants/{restaurantId}`
   - Purpose: Fetch restaurant details (name, address)

### Asynchronous (RabbitMQ)

#### Listens To
- **payment-result-queue**
  - Bound to: `payments-exchange`
  - Routing Key: `payment.result`
  - Event: `PaymentResultEvent`

## Security

- **JWT Authentication**: Required for API endpoints
- **User Authorization**: Users can only view their own notifications
- **Admin Access**: Admin role required for viewing all notifications
- **Email Security**: Uses TLS/STARTTLS for secure email transmission

## Testing

### Manual Testing with cURL

```bash
# Get user notifications
curl http://localhost:8085/notifications/user/1 \
  -H "Authorization: Bearer {your-jwt-token}"

# Get notification by ID
curl http://localhost:8085/notifications/1 \
  -H "Authorization: Bearer {your-jwt-token}"

# Resend notification email
curl -X POST http://localhost:8085/notifications/1/resend \
  -H "Authorization: Bearer {your-jwt-token}"
```

### Testing Email Functionality

1. **Configure Gmail Credentials**:
   ```bash
   export GMAIL_USERNAME=your-email@gmail.com
   export GMAIL_APP_PASSWORD=your-16-char-app-password
   ```

2. **Create Test Order**:
   - Use demo scripts to create an order
   - Check your email inbox for notification

3. **Monitor Logs**:
   ```bash
   docker logs notification-service -f
   ```

## Monitoring & Health

### Actuator Endpoints
- **Health**: http://localhost:8085/actuator/health
- **Info**: http://localhost:8085/actuator/info
- **Metrics**: http://localhost:8085/actuator/metrics

### Email Monitoring
- Check `emailSent` status in notification records
- Monitor SMTP connection errors in logs
- Track email delivery rates

### RabbitMQ Monitoring
- Monitor `payment-result-queue` consumer status
- Check message acknowledgment rates
- View unacknowledged messages

## Troubleshooting

### Common Issues

1. **Email Not Sending**
   ```
   Cause: Invalid Gmail credentials or App Password not set
   Solution: 
   - Verify Gmail username and app password
   - Enable 2FA and generate new app password
   - Check SMTP settings
   ```

2. **Authentication Failed (535 Error)**
   ```
   Cause: Using regular password instead of App Password
   Solution: Generate and use Gmail App Password
   ```

3. **Connection Timeout**
   ```
   Cause: Firewall blocking port 587
   Solution: Check network/firewall settings
   ```

4. **Service Call Failures**
   ```
   Cause: Auth/Order/Restaurant service unavailable
   Solution: Verify all dependent services are running
   ```

5. **Duplicate Notifications**
   ```
   Cause: Event redelivery without idempotency check
   Solution: Add unique constraint on (order_id, type)
   ```

## Business Logic

### Notification Types
- `ORDER_CONFIRMED`: Payment successful, order confirmed
- `ORDER_FAILED`: Payment failed
- `ORDER_CANCELLED`: Order cancelled by user

### Email Retry Logic
- Failed emails are marked with `emailSent = false`
- Can be retried using the resend endpoint
- Consider implementing automatic retry with exponential backoff

### Idempotency
- Prevent duplicate notifications for the same order event
- Check if notification already exists before creating

## Environment Variables

```bash
SPRING_DATASOURCE_URL=jdbc:mysql://mysql_notification:3306/notification_db
SPRING_DATASOURCE_USERNAME=root
SPRING_DATASOURCE_PASSWORD=root
SPRING_RABBITMQ_HOST=rabbitmq
GMAIL_USERNAME=your-email@gmail.com
GMAIL_APP_PASSWORD=your-app-password
SERVICE_AUTH_URL=http://auth-service:8081
SERVICE_ORDER_URL=http://order-service:8083
SERVICE_RESTAURANT_URL=http://restaurant-service:8082
SERVER_PORT=8085
```

## Performance Considerations

- **Async Email Sending**: Consider using @Async for email operations
- **Connection Pooling**: WebClient connection pooling for service calls
- **Circuit Breaker**: Implement resilience patterns for service calls
- **Batch Notifications**: Group multiple notifications if needed

## Alternative Notification Channels

### SMS Integration
```java
// Add Twilio dependency
<dependency>
    <groupId>com.twilio.sdk</groupId>
    <artifactId>twilio</artifactId>
</dependency>

// Send SMS
Twilio.init(accountSid, authToken);
Message.creator(
    new PhoneNumber("+91..."),
    new PhoneNumber(twilioNumber),
    "Your order #" + orderId + " is confirmed!"
).create();
```

### Push Notifications
- Firebase Cloud Messaging (FCM)
- Apple Push Notification Service (APNS)
- Web Push Notifications

### In-App Notifications
- WebSocket for real-time notifications
- Server-Sent Events (SSE)

## Future Enhancements

- [ ] SMS notifications via Twilio
- [ ] Push notifications (FCM/APNS)
- [ ] WhatsApp notifications
- [ ] In-app notification system
- [ ] Notification preferences management
- [ ] Email templates with HTML/CSS
- [ ] Notification scheduling
- [ ] Notification analytics
- [ ] Multi-language support
- [ ] Notification batching
- [ ] Retry mechanism with exponential backoff
- [ ] Dead letter queue for failed notifications

## Contributing

When contributing to this service:
1. Maintain event-driven architecture
2. Use WebClient for inter-service calls
3. Implement proper error handling for email failures
4. Add retry logic for transient failures
5. Update email templates appropriately
6. Test with real email accounts
7. Document notification types and flows

## Related Documentation

- [Main Project README](../README.md)
- [API Documentation](../API_DOCUMENTATION.md)
- [Architecture Overview](../ARCHITECTURE.md)
- [Email Notification Summary](../EMAIL_NOTIFICATION_SUMMARY.md)
- [Payment Service README](../payment-service/README.md)
- [Order Service README](../order-service/README.md)

## License

Part of the Food Ordering Microservices System - A demonstration project for microservices architecture.
