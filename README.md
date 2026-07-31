# 10services

10 Go microservices built as a single repository.

## Services

| Service         | Port | Path        |
|-----------------|------|-------------|
| user-service    | 9001 | /users      |
| order-service   | 9002 | /orders     |
| payment-service | 9003 | /payments   |
| inventory-service | 9004 | /items    |
| cart-service    | 9005 | /carts      |
| shipping-service | 9006 | /shipments |
| notification-service | 9007 | /notifications |
| review-service  | 9008 | /reviews    |
| coupon-service  | 9009 | /coupons    |
| analytics-service | 9010 | /metrics  |

## Build & Run

```bash
# build all services
go build ./...

# run a specific service
go run user-service/main.go
```

## License

MIT
