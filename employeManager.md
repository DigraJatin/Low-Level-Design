# Design: Employee-Manager Hierarchy System (C++)
This article provides a C++ implementation of an Employee-Manager management system, covering core entities, services, and complexity analysis.

## 1. Core Entities

### Employee Class
We use std::string for identifiers and a simple constructor. Getters return const references to avoid unnecessary copying. The constructor is marked explicit to prevent implicit conversions.

```cpp
#include <string>

class Employee {
private:
    std::string employeeId;
    std::string name;

public:
    explicit Employee(std::string id, std::string name) 
        : employeeId(std::move(id)), name(std::move(name)) {}

    const std::string& getEmployeeId() const {
        return employeeId;
    }

    const std::string& getName() const {
        return name;
    }
};
```

## 2. Employee Directory

The directory acts as a primary registry. We use std::unordered_map for O(1) average time complexity lookups. Employees are stored as unique_ptr to avoid copying and to enable proper memory management.

```cpp
#include <unordered_map>
#include <memory>

class EmployeeDirectory {
private:
    // Key: employee ID (string), Value: unique_ptr to Employee object
    // This map stores all employees and allows O(1) lookup by ID
    std::unordered_map<std::string, std::unique_ptr<Employee>> employees;

public:
    bool addEmployee(std::unique_ptr<Employee> employee) {
        const std::string& id = employee->getEmployeeId();
        if (employees.contains(id)) {
            return false; // Employee already exists
        }
        employees[id] = std::move(employee);
        return true;
    }

    // Returns a pointer to the employee if found, otherwise nullptr
    const Employee* getEmployee(const std::string& employeeId) const {
        auto it = employees.find(employeeId);
        return (it != employees.end()) ? it->second.get() : nullptr;
    }

    bool exists(const std::string& employeeId) const {
        return employees.contains(employeeId);
    }
};
```

## 3. Employee Manager Service

This service manages the relationships using two maps to ensure O(1) lookups for both managers and subordinates. Methods return bool for success/failure and use std::optional for not-found cases instead of empty strings.

```cpp
#include <unordered_map>
#include <unordered_set>
#include <vector>
#include <stdexcept>
#include <optional>

class EmployeeManagerService {
private:
    // Key: employee ID, Value: their manager's ID
    // Allows O(1) lookup of who manages a given employee
    std::unordered_map<std::string, std::string> employeeToManager;
    
    // Key: manager's ID, Value: set of all employees they manage
    // Allows O(1) lookup of all direct subordinates of a manager
    std::unordered_map<std::string, std::unordered_set<std::string>> managerToEmployees;

public:
    // getManager(employee) -> return managerId
    std::optional<std::string> getManager(const std::string& employeeId) const {
        auto it = employeeToManager.find(employeeId);
        if (it != employeeToManager.end()) {
            return it->second;
        }
        return std::nullopt;
    }

    // addEmployee(manager, employee)
    bool addEmployee(const std::string& managerId, const std::string& employeeId) {
        if (employeeToManager.contains(employeeId)) {
            return false; // Employee already has a manager
        }
        employeeToManager[employeeId] = managerId;
        managerToEmployees[managerId].insert(employeeId);
        return true;
    }

    // changeManager(employee, oldManager, newManager)
    bool changeManager(const std::string& employeeId,
                       const std::string& oldManagerId,
                       const std::string& newManagerId) {
        auto it = employeeToManager.find(employeeId);
        if (it == employeeToManager.end() || it->second != oldManagerId) {
            return false; // Employee not found or old manager mismatch
        }

        // Remove from old manager's set
        managerToEmployees[oldManagerId].erase(employeeId);

        // Add to new manager
        managerToEmployees[newManagerId].insert(employeeId);
        employeeToManager[employeeId] = newManagerId;
        return true;
    }

    const std::unordered_set<std::string>& getEmployees(const std::string& managerId) const {
        static const std::unordered_set<std::string> empty_set;
        auto it = managerToEmployees.find(managerId);
        return (it != managerToEmployees.end()) ? it->second : empty_set;
    }
};
```

## 4. API Layer (Controller)

In a real-world scenario, this would interface with a web framework (like Crow or Pistache).

```cpp
class EmployeeController {
private:
    EmployeeManagerService& service;

public:
    explicit EmployeeController(EmployeeManagerService& svc) : service(svc) {}

    std::optional<std::string> getManager(const std::string& employeeId) const {
        return service.getManager(employeeId);
    }

    bool addEmployee(const std::string& managerId, const std::string& employeeId) {
        return service.addEmployee(managerId, employeeId);
    }

    bool changeManager(const std::string& employeeId,
                       const std::string& oldManager,
                       const std::string& newManager) {
        return service.changeManager(employeeId, oldManager, newManager);
    }
};
```

## 5. Example Usage

```cpp
#include <iostream>

int main() {
    EmployeeManagerService service;
    EmployeeController controller(service);

    // Assign E1 and E2 to manager M1
    controller.addEmployee("M1", "E1");
    controller.addEmployee("M1", "E2");

    // Query who manages E1
    auto manager = controller.getManager("E1");
    std::cout << "Current Manager of E1: " << (manager ? *manager : "None") << std::endl;

    // Change E1's manager from M1 to M2
    if (controller.changeManager("E1", "M1", "M2")) {
        manager = controller.getManager("E1");
        std::cout << "New Manager of E1: " << (manager ? *manager : "None") << std::endl;
    } else {
        std::cerr << "Failed to change manager" << std::endl;
    }

    return 0;
}
```

### Expected Output

```
Current Manager of E1: M1
New Manager of E1: M2
```

## 6. Complexity Analysis

| Operation | Time Complexity | Details |
|-----------|-----------------|----------|
| getManager | O(1) | Hash map lookup for employeeToManager. |
| addEmployee | O(1) | Hash map insertion for both relationship maps. |
| changeManager | O(1) | Hash map removal and insertion. |

Space Complexity: O(N), where N is the number of employees, as we store each relationship in hash-based structures.

## 7. Design Improvements (Interview Discussion)
- **Cycle Detection**: Before addEmployee or changeManager, perform a traversal (DFS) to ensure the new manager is not a subordinate of the employee, preventing A -> B -> A cycles.
- **Hierarchy Queries**: 
  - getAllManagers(employeeId): Recursively fetch managers until the root is reached.
  - getAllSubordinates(managerId): Perform a BFS/DFS using the managerToEmployees map.
- **Thread Safety**: Use std::shared_mutex (C++17) to allow multiple concurrent readers but exclusive writers. Wrap map operations in std::lock_guard or std::unique_lock.
- **Memory Management**: In the Directory, use std::unique_ptr<Employee> or std::shared_ptr<Employee> if employees are passed around frequently to avoid unnecessary copying. (Already implemented in the improved code above)
- **Persistence**: Integrate with a relational database (SQLite/PostgreSQL) using an ORM or a Graph database (Neo4j) for deep hierarchy traversals.

## 8. Design Patterns Used (LLD Perspective)

This implementation follows several well-known design patterns commonly used in Low-Level Design (LLD) interviews:

- **Repository Pattern**: `EmployeeDirectory` acts as a repository that provides an abstraction over data storage. It encapsulates the logic for storing, retrieving, and querying employee objects, hiding the underlying data structure (unordered_map) from the rest of the application.

- **Service Layer Pattern**: `EmployeeManagerService` contains business logic for managing employee-manager relationships. It orchestrates operations and maintains the relationship maps, separating business rules from data access.

- **Controller/Facade Pattern**: `EmployeeController` provides a simplified interface to the complex subsystem. It acts as a facade that delegates to the service layer, making the API cleaner and easier to use.

- **Dependency Injection**: `EmployeeController` receives `EmployeeManagerService` via constructor injection. This promotes loose coupling and makes the code more testable (you can inject mock services for testing).

- **Data Transfer Object (DTO)**: The `Employee` class is a simple data carrier with getters/setters, used to transfer data between layers without any business logic.

- **Separation of Concerns**: Each class has a single, well-defined responsibility:
  - `Employee`: Data model
  - `EmployeeDirectory`: Data access/storage
  - `EmployeeManagerService`: Business logic
  - `EmployeeController`: API/interface layer

- **Strategy Pattern (Implicit)**: The use of `std::unordered_map` vs `std::map` could be seen as a strategy choice for O(1) vs O(log n) lookup, though not explicitly implemented as a strategy pattern here.

## 9. C++ Concepts Explained

This section explains the C++ concepts used in the implementation:

### `explicit` Keyword
```cpp
explicit Employee(std::string id, std::string name)
```
**What it means**: The `explicit` keyword prevents implicit conversions. Without it, the compiler could automatically convert a string to an Employee object in certain contexts, which might be unintended.

**Why use it**: Prevents accidental implicit conversions that could lead to bugs. For example:
```cpp
// Without explicit: This would compile but is probably unintended
void processEmployee(Employee emp);
processEmployee("John"); // Would implicitly convert string to Employee!

// With explicit: This won't compile, forcing explicit construction
processEmployee(Employee("John", "Doe")); // Must be explicit
```

### `std::move` and Move Semantics
```cpp
: employeeId(std::move(id)), name(std::move(name))
```
**What it means**: `std::move` casts a value to an rvalue reference, enabling move semantics instead of copy semantics.

**Why use it**: 
- **Performance**: Moving is O(1) while copying strings can be O(n) where n is string length
- **Avoids unnecessary allocations**: When moving, the source object's internal pointer is transferred to the destination, leaving the source in a valid but unspecified state
- **Example**: 
  ```cpp
  std::string a = "Hello"; // Allocates memory for "Hello"
  std::string b = a;       // Copy: Allocates NEW memory, copies "Hello"
  std::string c = std::move(a); // Move: Transfers pointer, a is now empty
  ```

**Why not pass by const reference in constructor**:
- The constructor takes ownership of the strings
- Using `std::string` (by value) + `std::move` allows both lvalue and rvalue arguments:
  ```cpp
  Employee e1("id1", "name1");           // rvalue, moved directly
  std::string id = "id2";
  std::string name = "name2";
  Employee e2(id, name);                // lvalue, moved into constructor
  ```
- If we used `const std::string&`, we'd always have to copy internally

### Returning `const std::string&`
```cpp
const std::string& getEmployeeId() const { return employeeId; }
```
**What it means**: Returns a constant reference to the member variable.

**Why use it**:
- **Performance**: Avoids copying the string (O(1) vs O(n))
- **Safety**: The `const` prevents modification through the reference
- **Lifetime safety**: Safe because the reference is to a member variable that outlives the object

**When to use vs return by value**:
- Use `const&` when returning member variables or objects that will outlive the call
- Use by value when returning temporary objects or when the caller needs a copy

### Returning Pointers
```cpp
const Employee* getEmployee(const std::string& employeeId) const
```
**What it means**: Returns a raw pointer to the Employee object (or nullptr if not found).

**Why use it**:
- **Optional semantics**: nullptr indicates "not found" without exceptions
- **Performance**: No copying of the Employee object
- **Direct access**: Caller can access the object without ownership transfer

**Alternatives considered**:
- `std::optional<std::reference_wrapper<Employee>>`: More modern but verbose
- `std::shared_ptr<Employee>`: Would imply shared ownership (not needed here)
- Throwing exception: Too heavy for "not found" case

**Safety**: The pointer is `const`, preventing modification through it. The pointer is valid as long as the EmployeeDirectory exists.

### `std::unique_ptr` and Smart Pointers
```cpp
std::unordered_map<std::string, std::unique_ptr<Employee>> employees;
```
**What it means**: `unique_ptr` represents exclusive ownership of dynamically allocated memory.

**Why use it**:
- **Automatic memory management**: Automatically deletes the object when the unique_ptr goes out of scope
- **No memory leaks**: Guaranteed cleanup even if exceptions occur
- **Move-only**: Cannot be copied, only moved, enforcing single ownership
- **Performance**: Zero overhead compared to raw pointers

**Example**:
```cpp
std::unique_ptr<Employee> emp = std::make_unique<Employee>("id", "name");
employees[id] = std::move(emp); // Ownership transferred to map
// emp is now nullptr, map owns the Employee
```

### `std::optional`
```cpp
std::optional<std::string> getManager(const std::string& employeeId) const
```
**What it means**: `optional` represents a value that may or may not be present.

**Why use it instead of empty string**:
- **Clearer intent**: Explicitly indicates "no value" vs "empty string"
- **Type-safe**: Cannot accidentally use an empty string as a valid ID
- **Modern C++**: Preferred over sentinel values like empty strings or -1

**Usage**:
```cpp
auto manager = service.getManager("E1");
if (manager) {
    std::cout << *manager; // Dereference to get the value
} else {
    std::cout << "No manager found";
}
```

### `const` Member Functions
```cpp
bool exists(const std::string& employeeId) const
```
**What it means**: The `const` after the parameter list promises not to modify any member variables.

**Why use it**:
- **Interface contract**: Tells callers the function won't modify the object
- **Allows calling on const objects**: Can be called on both const and non-const instances
- **Compiler enforcement**: Compiler will error if you try to modify members

**Example**:
```cpp
const EmployeeDirectory dir;
dir.exists("id"); // OK: exists() is const
dir.addEmployee(...); // ERROR: addEmployee() is not const
```

### `contains()` vs `find()`
```cpp
employees.contains(id)  // C++20
employees.find(id) != employees.end()  // Pre-C++20
```
**What it means**: Both check if a key exists in the map.

**Why use `contains()`**:
- **More readable**: Clearly expresses intent
- **C++20 feature**: Modern, preferred syntax
- **Same performance**: Both are O(1)

**Why `find()` is still used sometimes**:
- Need the iterator to access the value (like in `getEmployee`)
- Pre-C++20 compatibility

### Static Local Variable
```cpp
static const std::unordered_set<std::string> empty_set;
```
**What it means**: A variable that persists across function calls and is shared among all invocations.

**Why use it**:
- **Avoid reallocation**: Created once, reused every time the function is called
- **Thread-safe in C++11+**: Initialization is guaranteed to be thread-safe
- **Return reference to empty set**: Allows returning a reference when no employees found

**Alternative**: Could return `std::nullopt` or throw exception, but this allows consistent return type.