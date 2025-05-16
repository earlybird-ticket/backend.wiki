- 문제 상황

    - 예매 요청 API 발행시 이벤트는 정상적으로 발행됐으나 그 사이 트랜잭션에 문제가 생겨 DB에 정상적으로 데이터가 저장되지 않는 문제 발생
    - MSA 환경에서 서로 다른 서비스간 데이터 일관성 유지가 깨짐
    - Kafka 발행 실패 시 보상 처리가 복잡함

- 문제의 원인

    - `@Transactional` 어노테이션과 `Kafka Event 발행 시점`이 일치하지 않아 이벤트 발행이 보장되지 않음

- 해결 방안

    1. EventListener를 이용한 `TransactionManager.AFTER_COMMIT` 으로 커밋된 이후에 발급

    - 장점
        - 트랜잭션이 확실히 성공한 경우에만 이벤트를 발행 할 수 있다.
    - 단점
        - 트랜잭션 보장은 확실하지만 Event발행에 대해서는 보장받을 수 없다.
    - 코드

        ```java
            // 트랜잭션 커밋 후 실행
            @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
            public void handleViewEvent(ViewEvent event) {
                log.info("트랜잭션 커밋 후 Kafka 메시지 전송: BoardId = {}", event.getBoardId());
                kafkaProducer.sendReservationEvent(event.getreservationId(), event.getPassportDto());
            }
        ```

    2. `Outbox패턴`을 사용해여 원자성을 보장한 이벤트 발행 ✅

    - 장점
        - Outbox로 발행에 대한 트랜잭션을 생성하여 원자성을 지킴
        - Outbox 발행 실패시 재시도 전략 또는 DLQ를 별도 생성하여 장애에 대한 손쉬운 대처가 가능
    - 단점

      현재 비동기로 발행된 이벤트를 CompletetableFutre로 모아서 한 번에 발행하는 방식으로 별도의 Thread가 생성되어 traceId 추적이 어렵고 Tranasaction을 확인할 수 있는
      수단이 필요

    - 코드

        ```java
         List<CompletableFuture<Outbox>> futures = pendingOutboxes.stream()
                                   .map(outbox -> {
                                       String topic = Objects.requireNonNull(outbox.getEventType()).getTopic();
                                       String key = outbox.getAggregateId().toString();
                                       String payload = outbox.getPayload();
        
                                       ProducerRecord<String, String> record = new ProducerRecord<>(topic,key,payload);
                                       if (traceId != null) {
                                           record.headers().add(TRACE_ID,traceId.getBytes(StandardCharsets.UTF_8));
                                       }
                                       return kafkaTemplate.send(record)
        ```

    </aside>

- `Producer & Consumer` 간의 타입 일치 및 직렬화 역직렬화 문제 해결

    <aside>
