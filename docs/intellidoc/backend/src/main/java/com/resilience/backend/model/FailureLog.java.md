# Documentation: `backend/src/main/java/com/resilience/backend/model/FailureLog.java`

### 🎯 Purpose & Scope
The `FailureLog` entity serves as the authoritative audit trail for all failure events within the ResilienceOS ecosystem. It captures the who, what, when, and how much of each disruption, enabling post-incident analysis, cost tracking, and cascade visualization. This model is central to the system's observability layer, supporting reporting dashboards and resilience metric calculations.

### 🏗️ Architecture & Component Design
- **Design Patterns**: Standard JPA Entity with Lombok `@Data` for boilerplate reduction (getters, setters, `toString`, `equals`, `hashCode`). Follows Spring Data JPA conventions for persistence.
- **Interacting Components**: 
  - Persisted via `FailureLogRepository` (Spring Data JPA repository, not shown but implied by package structure).
  - Queried by analytics services, dashboard widgets, and incident response tools.
  - Referenced by `DatabaseSeeder` during initial dataset population.
- **Class/Module Structure**: A single, focused domain model representing one failure incident row. No inner classes or nested types. Stands alone as a persistence entity.

### 📦 Key Functions / Classes
| Name | Type | Description |
|------|------|-------------|
| `id` | `Long` | Primary key; auto-generated using `IDENTITY` strategy. Unique identifier per failure log entry. |
| `nodeName` | `String` | Name of the node (e.g., "AWS region (Frankfurt)") that experienced the failure. |
| `failureType` | `String` | Categorizes the failure mechanism, e.g., `"MANUAL_KILL"` or `"CASCADE"`. Enables grouping and filtering. |
| `costAtTimeOfFailure` | `Double` | Estimated financial cost incurred at the exact moment of failure. Used in ROI and impact analysis. |
| `timestamp` | `LocalDateTime` | Exact date and time the failure was recorded. Defaults to `LocalDateTime.now()` at construction. |
| `FailureLog()` | constructor | Default no-arg constructor required by JPA/hibernate instantiation. |
| `FailureLog(String nodeName, String failureType, Double cost)` | constructor | Parameterized constructor. Initializes core fields and auto-sets `timestamp` to current time. |

### ⚙️ Logic Flow & Implementation Details
1. **Entity Lifecycle**: Upon persistence, Hibernate manages the `id` generation via database identity column. The `timestamp` is set once at object creation and remains immutable.
2. **Constructor Behavior**: The default constructor satisfies JPA requirements. The parameterized constructor provides a convenient way to create `FailureLog` instances with semantic meaning, automatically stamping the occurrence time.
3. **Data Integrity**: Lombok `@Data` ensures consistent getter/setter generation, but developers must ensure `nodeName` and `failureType` are non-null per business rules (validated at the service/repository layer, not enforced at the entity level currently).
4. **Typical Workflow**: 
   - Service layer creates a `FailureLog` instance when a node failure is detected.
   - Repository saves the entity to the relational database.
   - Queries filter by `failureType`, `nodeName`, or timestamp range for reporting.
5. **Edge Cases**: 
   - `costAtTimeOfFailure` may be `0.0` for non-financial failures (e.g., safety incidents, though this domain tracks cost).
   - `failureType` values are currently free-form strings; consider an `enum` if the set of types stabilizes.

### 🔗 Dependencies & Integrations
- **Internal Modules**: `com.resilience.backend.model` package; implicitly relies on `ChaosNodeRepository` and `FailureLogRepository` for data access.
- **External Libraries**: 
  - `jakarta.persistence.*` (JPA standard) for `@Entity`, `@Id`, `@GeneratedValue`, `@Column` (implicit via field).
  - `lombok.Data` for