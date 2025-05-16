- 문제 상황

    - Kafka를 통해 도메인 이벤트를 발행하고 소비하는 과정에서, Producer에서 보낸 이벤트 메세지의 payload타입과 구조가 Consumer쪽에서 역직렬화시 정확히 일치하지 않아 런타임에서
      JsomMappingException, ClassCastException등 역직렬화 실패 문제가 발생

- 문제의 원인

    - Kafka 메세지는 모두 JSON포맷으로 전송되지만 Consumer쪽에서 메세지를 수신한 이후 다시 정확한 타입으로 역직렬화해야 하며, 이 과정에서 eventType → payloadClass 매핑 로직이
      부정확한 경우 오류가 발생
    - 또한 개발자가 직접 ConsumerRecord<String,String>을 받아 수신할 경우 직렬화/역직렬화를 개발자가 직접 컨트롤해야 하므로 실수가 생기기 쉬움

- 해결 방식

    1. `EventType`기반 타입 매핑 적용

    - 각 Kafka메세지는 공통적으로 eventType 필드르 포함하도록 설계
    - eventType ↔ eventType Enum과 연결되어 해당 타입에 따라 payload클래스 타입을 명시적으로 매핑
        - 코드

            ```java
            EventType eventType = EventType.from(typeStr);
            Class<? extends EventPayload> payloadType = eventType.getPayloadClass();
            ```

    2. `EventFactory` 클래스 도입

    - ObejctMapper를 활용해 eventType에 따라 적절한 자식 타입으로 파싱할 수 있도록 동적 역직렬화 로직을 분리
    - constructParameterType(Event.class, payloadClass)을 사용해서 제네릭 타입도 정확히 역직렬화 할 수 있도록 처리함
        - 코드

            ```java
            public Event<? extends EventPayload> createEvent(String json) {
                    try {
                        ObjectMapper objectMapper = new ObjectMapper();
                        objectMapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES,
                                               false);
                        objectMapper.configure(DeserializationFeature.ACCEPT_FLOAT_AS_INT,
                                               true);
                        objectMapper.registerModule(new JavaTimeModule());
            
                        // eventType 추출
                        String typeStr = objectMapper.readTree(json)
                                                     .get("eventType")
                                                     .asText();
                        log.info("받아온 데이터 :{}",
                                 typeStr);
                        EventType eventType = EventType.from(typeStr);
                        if (eventType == null) {
                            throw new IllegalArgumentException("Unknown eventType: " + typeStr);
                        }
            
                        // payload 타입 매핑 및 역직렬화
                        Class<? extends EventPayload> payloadType = eventType.getPayloadClass();
                        JavaType javaType = objectMapper.getTypeFactory()
                                                        .constructParametricType(Event.class,
                                                                                 payloadType);
                        log.info("type ={}",
                                 javaType);
                        return objectMapper.readValue(json,
                                                      javaType);
                    } catch (Exception e) {
                        throw new IllegalArgumentException("Failed to deserialize Event: " + e.getMessage(),
                                                           e);
                    }
                }
            ```

    3. `EventHandler` & `Dispatcher` 패턴 도입

    - Event<T> 객체를 Kafka Consumer에서 직접 처리하지 않고 이벤트 타입에 따라 핸들러를 분기할 수 있도록 EventHandler<T> 인터페이스와 EventDispatcher를 도입하여 단일
      진입점에서 유연한 분기처리를 수행하고 각 핸들러는 비즈니스 책임만 갖도록 책임 분리가 이루어짐
        - 코드

            ```java
             @SuppressWarnings("unchecked")
                @Override
                public <T extends EventPayload> void handle(Event<T> event) {
                    handlerList.stream()
                               .filter(handler -> supports(handler,
                                                           event))
                               .map(handler -> (EventHandler<T>) handler)
                               .findFirst()
                               .ifPresentOrElse(handler -> handler.handle(event),
                                                () -> log.error("No handler found for event type: {}",
                                                                event.getEventType()));
                }
            
                @SuppressWarnings("unchecked")
                private <T extends EventPayload> boolean supports(EventHandler<?> handler,
                                                                  Event<T> event) {
                    return ((EventHandler<T>) handler).support(event);
                }
            ```