# Documentation: `backend/src/main/java/com/resilience/backend/dto/FailureStats.java`

### 🎯 Purpose & Scope
The `FailureStats` class is a Data Transfer Object (DTO) responsible for encapsulating aggregated failure metrics for a single chaos node. It serves as the primary contract for transmitting failure statistics (failure count and total monetary loss) from the repository layer to the service or presentation layer. The object is immutable in intent, initialized solely via its constructor, and its getters enable seamless JSON serialization/deserialization by frameworks like Jackson or Moshi.

### 🏗️ Architecture & Component Design
- **Design Pattern**: Pure POJO DTO pattern; acts as a projection target for JPQL `new` constructor queries.
- **Interacting Components**: 
  - **Consumer**: `FailureLogRepository.findTopFailures()` directly maps query results to `FailureStats` instances.
  - **Producer**: Typically consumed by `ChaosNodeController` or `Analytics/Dashboard` frontend components via REST API.
- **Module Structure**: Resides in the `dto` package, deliberately kept free of business logic or annotations beyond getters. This separation ensures the repository can project domain aggregates without exposing entity internals.

### 📦 Key Functions / Classes
| Name | Type | Description |
|------|------|-------------|
| `nodeName` | `String` | The unique identifier/name of the chaos node associated with these statistics. |
| `failureCount` | `Long` | Total number of non-auto-recovery failures recorded for this node. |
| `totalLost` | `Double` | Cumulative monetary loss (in currency units) attributed to failures for this node. |
| `FailureStats(String, Long, Double)` | Constructor | Initializes a new instance with the specified node name, failure count, and total lost value. |
| `getNodeName()` | `String` | Getter method invoked by JSON serializers to populate/read the `nodeName` field. |
| `getFailureCount()` | `Long` | Getter method for the total failure count. |
| `getTotalLost()` | `Double` | Getter method for the total monetary loss. |

### ⚙️ Logic Flow & Implementation Details
- **Instantiation**: `FailureStats` objects are typically created by the Spring Data JPA query mechanism in `FailureLogRepository.findTopFailures()`, which uses the JPQL `new com.resilience.backend.dto.FailureStats(...)` constructor syntax.
- **Getter Role**: The getters are essential for JSON conversion; without them, frameworks would lack access to private field values during serialization/deserialization cycles.
- **Immutability**: While not enforced via `final` or records, the design intent is that once constructed, the object represents a snapshot of statistics and is not mutated in-place.

### 🔗 Dependencies & Integrations
- **Internal Modules**: Used exclusively by `backend/src/main/java/com/resilience/backend/repository/FailureLogRepository.java` as a projection DTO.
- **External Libraries**: No direct dependencies beyond the Java standard library; relies on the JSON serialization framework (Jackson/Moshi) configured in the Spring Boot application to utilize the getters.
- **Framework Integration**: Spring Data JPA `@Query` with `new` constructor projection; compatible with Spring MVC/REST controllers for API responses.