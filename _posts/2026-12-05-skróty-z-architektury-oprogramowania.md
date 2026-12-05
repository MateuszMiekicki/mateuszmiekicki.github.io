---
title: Skróty z architektury oprogramowania
date: 2026-12-05 14:00:00 +0100
categories: [architecture]
tags: [distributed-systems, reliability, patterns]
language: pl
---

<p><strong>Język:</strong> Polski</p>

Skróty pojawiają się w rozmowach o architekturze bardzo szybko. Działają najlepiej wtedy, gdy oznaczają konkretny problem lub kompromis, a nie tylko nazwę technologii. Poniższy słownik obejmuje najważniejsze pojęcia związane ze spójnością, komunikacją, niezawodnością i projektowaniem systemów.

## 1. Spójność, dane i systemy rozproszone

**CAP** (*Consistency, Availability, Partition tolerance*) opisuje ograniczenia systemu rozproszonego podczas awarii sieci. Podczas podziału sieci trzeba wybierać między spójnością a dostępnością. Natomiast **PACELC** rozszerza tę teorię: przy braku podziału wybór dotyczy opóźnienia lub spójności.

**ACID** (*Atomicity, Consistency, Isolation, Durability*) to klasyczne gwarancje transakcyjne. **Atomowość** oznacza, że transakcja jest wykonywana w całości albo nie jest wykonywana wcale. **Spójność** utrzymuje poprawny stan danych, **izolacja** ogranicza wpływ jednoczesnych operacji, a **trwałość** zapewnia zachowanie zatwierdzonych zmian.

**BASE** (*Basically Available, Soft state, Eventual consistency*) jest modelem nastawionym na wysoką dostępność i docieranie do spójności z czasem. Nie zapewnia natychmiastowego zgodnego widoku danych dla każdego węzła i jest częsty w systemach opartych na replikacji.

**CRDT** (*Conflict-free Replicated Data Types*) pozwalają wielu replikom wykonywać operacje bezpośrednio i później łączyć je bez konfliktu. Jest to szczególnie przydatne w edytorach współdzielonych i systemach działających w trybie offline.

**2PC / 3PC** (*Two-Phase / Three-Phase Commit*) to protokoły rozproszonych transakcji atomowych. Dzielą zatwierdzanie na fazy, ale mogą tworzyć blokady i zależność od koordynatora. W wielu nowoczesnych systemach zamiast nich stosuje się **Sagę** lub inne procesy kompensacyjne.

**Saga** jest sekwencją lokalnych transakcji. Każdy krok publikuje zdarzenie lub wywołuje następny krok; gdy operacja zakończy się niepowodzeniem, poprzednie kroki są kompensowane. Wzorzec oferuje lepszą skalowalność niż rozproszony commit, lecz wymaga jawnego projektowania powrotu do poprawnego stanu.

**CDC** (*Change Data Capture*) przechwytuje zmiany w bazie i publikuje je jako strumień zdarzeń. **CQRS** (*Command Query Responsibility Segregation*) rozdziela operacje zapisujące od operacji odczytowych. **Event Sourcing** przechowuje sekwencję niezmiennych zdarzeń zamiast tylko bieżącego stanu. Trzy te wzorce często współpracują, ale nie muszą być używane razem.

**OLTP** (*Online Transaction Processing*) obsługuje bieżące operacje, takie jak zamówienia i płatności. **OLAP** (*Online Analytical Processing*) wspiera agregacje i analizy w hurtowniach danych.

**Replikacja** tworzy dodatkowe kopie danych. Może zwiększać dostępność i przyspieszać odczyt, ale wymaga wyboru sposobu propagacji i rozwiązywania konfliktów. **Sharding** dzieli dane i obciążenie między wiele partycji. Poprawia skalowalność, lecz utrudnia zapytania obejmujące wiele partycji i wymaga dbałości o równomierny rozkład danych.

**Consensus** oznacza osiągnięcie wspólnej decyzji przez rozproszone węzły pomimo awarii części z nich. Algorytmy takie jak Raft i Paxos są podstawą rozproszonych baz danych i mechanizmów wyboru lidera.

## 2. Integracja, komunikacja i architektura usług

**EDA** (*Event-Driven Architecture*) to architektura sterowana zdarzeniami. **SOA** (*Service-Oriented Architecture*) organizuje systemy wokół usług i kontraktów integracyjnych, natomiast **MSA** (*Microservices Architecture*) dzieli aplikację na niezależnie wdrażane, małe usługi.

**API** (*Application Programming Interface*) jest kontraktem komunikacyjnym. Do najczęstszych podejść należą REST, gRPC i GraphQL. **RPC** (*Remote Procedure Call*) oznacza wywołanie zdalnej operacji. **gRPC** bazuje na HTTP/2 i Protobuf.

**MQ** (*Message Queue*), **AMQP** i **MQTT** obejmują różne technologie kolejkowania i komunikacji. Kolejka może buforować obciążenie i rozdzielać momenty wykonywania operacji. **DLQ** (*Dead Letter Queue*) przechowuje wiadomości, których nie udało się przetworzyć po określonej liczbie prób.

**Idempotencja** oznacza, że wielokrotne wykonanie tej samej operacji przynosi taki sam efekt jak wykonanie jej raz. Jest szczególnie ważna przy ponawianiu wywołań HTTP, wiadomości i zadań.

**DDD** (*Domain-Driven Design*) projektuje system wokół rzeczywistego języka i reguł domeny. **Bounded Context** oddziela znaczenie pojęć w różnych częściach systemu, a **Aggregate** grupuje zmieniany razem obiekty i chroni ich niezmienniki.

**BFF** (*Backend for Frontend*) tworzy warstwę pośrednią dopasowaną do konkretnego typu klienta. **DTO** (*Data Transfer Object*) przenosi dane między warstwami albo usługami bez logiki domenowej.

**API Gateway** jest jednym punktem wejścia dla ruchu zewnętrznego. Może wykonywać routing, uwierzytelnianie, agregację i ograniczanie częstości żądań.

## 3. Niezawodność, skalowanie i odporność na awarie

**HA** (*High Availability*) oznacza wysoką dostępność, często przedstawianą w dziewiątkach: 99,9% lub 99,99% dostępności. **DR** (*Disaster Recovery*) opisuje sposób odtwarzania działania po katastroficznej awarii.

**RPO** (*Recovery Point Objective*) określa maksymalną dopuszczalną utratę danych, na przykład pięć minut zmian. **RTO** (*Recovery Time Objective*) określa maksymalny czas przywrócenia działania. Obie wartości mogą prowadzić do bardzo różnych kosztów i architektur.

**SLA** (*Service Level Agreement*) jest umową dotyczącą poziomu usług. **SLO** (*Service Level Objective*) jest wewnętrznym celem jakościowym, a **SLI** (*Service Level Indicator*) jest mierzalnym wskaźnikiem, takim jak odsetek odpowiedzi poniżej ustalonego czasu.

**MTBF** (*Mean Time Between Failures*) oznacza średni czas między awariami. **MTTR** (*Mean Time To Recovery*) oznacza średni czas wykrycia i naprawy błędu albo przywrócenia usługi.

**Load Balancer** rozdziela obciążenie między instancje usług. **CDN** (*Content Delivery Network*) dostarcza treści z serwerów położonych blisko użytkowników. **Circuit Breaker** zatrzymuje wywołania do niedostępnego komponentu, a **Bulkhead** izoluje zasoby, aby awaria jednego obszaru nie wyczerpała całego systemu.

**Rate limiting** ogranicza liczbę żądań w określonym czasie. **Backpressure** informuje producenta o konieczności zwolnienia przepływu danych, zamiast pozwalać kolejkom nieograniczenie rosnąć. **Retry z backoffem** ponawia operację z wydłużającymi się przerwami i powinien być ograniczony strategią timeoutów i jitterem.

**Caching** przechowuje często używane dane bliżej miejsca ich odczytu. Cache może skracać opóźnienie i obciążenie baz danych, lecz wprowadza też problem aktualności i poprawnej invalidacji.

**Timeout** ogranicza czas oczekiwania na zależność, a **bulkhead** chroni puli wątków, połączeń lub procesów przed przejęciem przez jedną awarię. Połączenie tych mechanizmów ogranicza kaskadowe błędy.

## 4. Wzorce obiektowe i systemy czasu rzeczywistego

**DI** (*Dependency Injection*) wstrzykuje zależności do komponentu. **IoC** (*Inversion of Control*) odwraca odpowiedzialność za sterowanie, często poprzez kontener, framework albo mechanizm zdarzeń.

**SOLID** to zestaw zasad projektowania obiektowego: **SRP**, **OCP**, **LSP**, **ISP** i **DIP**. Pomagają ograniczać sprzężenia i utrzymywać kod podatny na kontrolowane zmiany, lecz nie zastępują oceny konkretnego kontekstu.

**FSM** (*Finite State Machine*) opisuje system za pomocą skończonego zbioru stanów i przejść. **HSM** (*Hierarchical State Machine*) dodaje hierarchię stanów i dziedziczenie zachowania. **AO** (*Active Object*) posiada własną kolejkę zdarzeń i kontekst wykonania.

**RTOS** (*Real-Time Operating System*) udostępnia mechanizmy planowania i synchronizacji dla aplikacji o wymaganiach czasowych. **ISR** (*Interrupt Service Routine*) obsługuje przerwanie i powinna być krótka oraz deterministyczna.

**DMA** (*Direct Memory Access*) pozwala peryferiom przenosić dane bez ciągłego udziału CPU. **IPC** (*Inter-Process Communication*) obejmuje komunikację między procesami przez kolejki, pamięć dzieloną, gniazda lub kanały.

**RAII** (*Resource Acquisition Is Initialization*) wiąże cykl życia zasobu z czasem życia obiektu, co jest istotne w C++ i mniej typowe w innych językach. **UB** (*Undefined Behavior*) oznacza zachowanie nieokreślone przez specyfikację języka i jest szczególnie ważne w C, C++ oraz blokach `unsafe` w Rust.

## 5. Bezpieczeństwo i tożsamość

**AuthN** (*Authentication*) odpowiada na pytanie, kim jest podmiot. **AuthZ** (*Authorization*) odpowiada na pytanie, co podmiot może zrobić.

**RBAC** (*Role-Based Access Control*) przypisuje uprawnienia na podstawie ról. **ABAC** (*Attribute-Based Access Control*) podejmuje decyzje na podstawie atrybutów użytkownika, zasobu i otoczenia.

**OIDC** (*OpenID Connect*) dodaje warstwę tożsamości do OAuth 2.0. **OAuth 2.0** deleguje uprawnienia do zasobów, a **JWT** jest formatem tokenów. Oznaczanie JWT jako sesji nie sprawia, że staje się on bezpieczniejszy: nadal trzeba zarządzać czasem życia, odwoływaniem i dostępnymi zakresami.

**TLS** szyfruje komunikację transportową. **mTLS** (*Mutual TLS*) uwierzytelnia obie strony przy użyciu certyfikatów i jest często używany między usługami.

**Zero Trust** zakłada „nigdy nie ufaj, zawsze weryfikuj”, także wewnątrz sieci prywatnej. Decyzje dostępu powinny być ciągle ograniczane przez tożsamość, kontekst i minimalne uprawnienia.

**VPC** (*Virtual Private Cloud*) to logicznie wydzielona sieć w chmurze z własnymi podsieciami i regułami ruchu. **WAF** (*Web Application Firewall*) filtruje ruch internetowy na poziomie aplikacji, a **Secrets Management** centralizuje i kontroluje dostęp do kluczy oraz poświadczeń.

## 6. Observability i wdrożenia

**o11y** (*Observability*) opisuje możliwość zrozumienia stanu wewnętrznego systemu na podstawie jego danych zewnętrznych. Tradycyjnie opiera się na logach, metrykach i trasach.

**Structured logging** zapisuje logi jako uporządkowane pola. **Metrics** są numerycznymi pomiarami agregowanymi w czasie. **Tracing** śledzi pojedyncze żądanie lub transakcję przez wiele usług i pozwala badać opóźnienia oraz błędy.

**CI** (*Continuous Integration*) automatycznie integruje i testuje zmiany. **CD** (*Continuous Delivery lub Deployment*) oznacza automatyczne dostarczanie albo wdrażanie zmian do środowiska. **IaC** (*Infrastructure as Code*) definiuje infrastrukturę w kodzie i umożliwia powtarzalne środowiska.

**Blue-Green Deployment** przełącza ruch między dwoma środowiskami. **Canary Deployment** stopniowo kieruje część ruchu do nowej wersji. **Feature Flag** pozwala oddzielić wdrożenie kodu od aktywacji funkcji i szybko wyłączyć zmianę bez ponownego wydania.

**SRE** (*Site Reliability Engineering*) łączy zasady inżynierii z utrzymywaniem usług. Kluczowymi narzędziami są SLO, budżet błędów i automatyzacja operacji. **Toil** oznacza powtarzalną, ręczną pracę operacyjną, którą warto usuwać lub automatyzować.

## 7. Inne ważne wzorce i decyzje

**ADR** (*Architecture Decision Record*) zapisuje ważną decyzję, jej kontekst, rozważane opcje i konsekwencje. Jest pomocny, ponieważ architektura ma sens w czasie powstania decyzji, a później może zostać źle zrozumiana.

**PoC** (*Proof of Concept*) weryfikuje wykonalność techniczną. **MVP** (*Minimum Viable Product*) dostarcza najmniejszy zestaw funkcji dający użytkownikom wartość i możliwość zebrania informacji zwrotnych.

**Strangler Fig** stopniowo zastępuje fragment starego systemu nową implementacją zamiast wykonywać jednorazową migrację. **Outbox** zapisuje zdarzenia wraz ze zmianą bazy w jednej transakcji i później wysyła je niezawodnie. **Inbox** sprawdza, czy taka sama wiadomość nie została już przetworzona.

**Sidecar** dodaje pomocniczy proces obok głównej usługi. Może obsługiwać proxy, telemetrię lub bezpieczeństwo. **Anti-Corruption Layer** chroni nową domenę przed terminologią i modelem starego albo zewnętrznego systemu.

W praktyce liczy się nie liczba zapamiętanych skrótów, ale umiejętność nazwania kompromisu: spójność a opóźnienie, prostota a skalowalność, koszty a dostępność, szybkie wdrożenie a długoterminowa utrzymalność.
