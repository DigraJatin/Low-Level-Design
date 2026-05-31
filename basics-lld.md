# LLD Basics — Must-Know Before Solving Problems (C++ Oriented)

> Everything you need internalized *before* you touch an LLD problem. OOP, SOLID, patterns, C++ idioms, concurrency — all in one place.

---

# PART A — OOP Fundamentals in C++

## 1. The Four Pillars

| Pillar | What | C++ mechanism |
|---|---|---|
| **Encapsulation** | hide internals, expose a clean interface | `private`/`protected` members, public methods |
| **Abstraction** | show *what* not *how* | pure virtual functions (abstract base class) |
| **Inheritance** | "is-a" relationship, share common interface | `class Car : public Vehicle` |
| **Polymorphism** | same interface, different behavior at runtime | `virtual` + override; call through base pointer |

### Polymorphism — the one that matters most in LLD
```cpp
class Shape {
public:
    virtual ~Shape() = default;
    virtual double area() const = 0;  // pure virtual → abstract
};

class Circle : public Shape {
    double r;
public:
    Circle(double r) : r(r) {}
    double area() const override { return 3.14159 * r * r; }
};

// Usage: std::unique_ptr<Shape> s = std::make_unique<Circle>(5.0);
// s->area() dispatches to Circle::area() at runtime.
```
**Key rule:** if a class has *any* virtual function, give it a **virtual destructor** — otherwise deleting through a base pointer is undefined behavior.

## 2. Abstract Class = Interface in C++
C++ has no `interface` keyword. An **abstract base class** with only pure virtuals is the equivalent.
```cpp
class IPricingStrategy {
public:
    virtual ~IPricingStrategy() = default;
    virtual double calculate(int minutes) const = 0;
    // no data members, no implementation → pure interface
};
```
- Prefix with `I` (optional convention) to signal "this is an interface."
- Concrete classes inherit and implement all pure virtuals.

## 3. Composition vs Inheritance
| | Composition ("has-a") | Inheritance ("is-a") |
|---|---|---|
| **Coupling** | loose — swap at runtime | tight — locked at compile time |
| **Flexibility** | inject any conforming object | must subclass to change |
| **C++ signal** | member `unique_ptr<Interface>` | `: public Base` |
| **Reflex** | **default choice** | use only when true "is-a" + polymorphism needed |

**One-liner:** *"Prefer composition over inheritance."* — you'll say this in every round.

## 4. Enum Class (type-safe enums)
```cpp
enum class VehicleType { Car, Bike, Truck };
enum class OrderStatus { Placed, Paid, Shipped, Delivered, Cancelled };
```
- Always `enum class` (scoped), never plain `enum` (leaks into surrounding scope).
- Use for **variants** and **state machines**.

---

# PART B — SOLID Principles (with C++ examples)

Every LLD problem rewards you for applying these. Say the name + prove it.

## S — Single Responsibility Principle
> A class has **one reason to change**.

- `ParkingLot` manages spots. `PricingStrategy` calculates fees. They don't know about each other's internals.
- **Violation smell:** a class doing parsing AND validation AND storage.

## O — Open/Closed Principle
> Open for **extension**, closed for **modification**.

- Add a new `WeekendPricing : public IPricingStrategy` → no existing code changes.
- Enabled by **Strategy, Factory, Observer** patterns.

## L — Liskov Substitution Principle
> Any subclass must be usable wherever the base type is expected, without surprises.

- If `Bird` has `fly()`, then `Penguin : public Bird` breaks LSP. Fix: separate `IFlyable` interface.

## I — Interface Segregation Principle
> Many small interfaces > one fat one.

```cpp
// Bad: one mega-interface
class IWorker {
    virtual void code() = 0;
    virtual void managePeople() = 0; // not every worker manages
};

// Good: split
class ICoder   { virtual void code() = 0; };
class IManager { virtual void managePeople() = 0; };
```

## D — Dependency Inversion Principle
> Depend on **abstractions** (interfaces), not concrete classes.

```cpp
class ParkingLot {
    std::unique_ptr<IPricingStrategy> pricing;  // depends on interface
public:
    ParkingLot(std::unique_ptr<IPricingStrategy> p) : pricing(std::move(p)) {}
};
// Inject any concrete strategy at construction → testable, swappable.
```
- This is **constructor injection** — the most common DI form in C++.

---

# PART C — Design Patterns (the 6 that cover ~90% of LLD)

| Pattern | When to reach for it | Shape in C++ |
|---|---|---|
| **Strategy** | a behavior/algorithm varies | interface + inject via `unique_ptr` |
| **Factory** | creation depends on type/input | static method returns `unique_ptr<Base>` |
| **State** | object has a lifecycle (placed→shipped) | state interface + `setState()` |
| **Observer** | one change notifies many listeners | subject holds `vector<Observer*>` |
| **Decorator** | layered optional behavior (toppings) | wrapper inherits same interface, delegates |
| **Singleton** | exactly one instance (config, manager) | `static T& instance()` with `static T obj;` |

### Strategy (the most used)
```cpp
class ISortStrategy {
public:
    virtual ~ISortStrategy() = default;
    virtual void sort(std::vector<int>& v) const = 0;
};

class QuickSort : public ISortStrategy {
public:
    void sort(std::vector<int>& v) const override { /* ... */ }
};

class Sorter {
    std::unique_ptr<ISortStrategy> strategy;
public:
    Sorter(std::unique_ptr<ISortStrategy> s) : strategy(std::move(s)) {}
    void doSort(std::vector<int>& v) { strategy->sort(v); }
    void setStrategy(std::unique_ptr<ISortStrategy> s) { strategy = std::move(s); }
};
```

### Factory
```cpp
class VehicleFactory {
public:
    static std::unique_ptr<Vehicle> create(VehicleType type) {
        switch (type) {
            case VehicleType::Car:   return std::make_unique<Car>();
            case VehicleType::Bike:  return std::make_unique<Bike>();
            case VehicleType::Truck: return std::make_unique<Truck>();
        }
        throw std::invalid_argument("Unknown vehicle type");
    }
};
```

### Observer
```cpp
class IObserver {
public:
    virtual ~IObserver() = default;
    virtual void onEvent(const Event& e) = 0;
};

class EventBus {
    std::vector<IObserver*> listeners;  // non-owning
public:
    void subscribe(IObserver* obs) { listeners.push_back(obs); }
    void notify(const Event& e) {
        for (auto* obs : listeners) obs->onEvent(e);
    }
};
```

### Singleton (thread-safe, modern C++)
```cpp
class Config {
    Config() = default;
public:
    Config(const Config&) = delete;
    Config& operator=(const Config&) = delete;
    static Config& instance() {
        static Config cfg;   // guaranteed thread-safe since C++11 (magic statics)
        return cfg;
    }
};
```

### Also know by name
- **Builder** — complex object construction step-by-step.
- **Command** — encapsulate action as object (undo/redo, queue actions).
- **Adapter** — wrap an incompatible API behind your interface.
- **Composite** — tree of objects (file system, UI widgets).

---

# PART D — C++ Ownership & Memory Idioms

## Smart Pointer Cheat Sheet
| Pointer | Meaning | Use in LLD |
|---|---|---|
| `std::unique_ptr<T>` | **sole owner** — moves, never copies | **composition** (ParkingLot owns Spots) |
| `std::shared_ptr<T>` | **shared ownership** — ref-counted | only when *truly* shared (rare) |
| `std::weak_ptr<T>` | non-owning ref to shared_ptr (no ref-count) | break cycles (Observer back-ref) |
| raw `T*` or `T&` | **non-owning** — someone else's lifetime | association / "uses" relationship |

**Rule of thumb:** default to `unique_ptr`. Reach for `shared_ptr` only when multiple owners genuinely exist.

## Rule of Zero / Five
- **Rule of Zero:** if your class only holds smart pointers and standard containers, write **no** destructor, copy/move constructors, or assignment operators — the defaults do the right thing.
- **Rule of Five:** if you manage a raw resource (raw `new`, file handle), you must define **all five**: destructor, copy ctor, copy assign, move ctor, move assign.
- **Reflex:** use smart pointers → Rule of Zero → less code, fewer bugs.

## RAII (Resource Acquisition Is Initialization)
Acquire in constructor, release in destructor. `unique_ptr`, `lock_guard`, `fstream` — all RAII.
```cpp
{
    std::lock_guard<std::mutex> lock(mtx);  // acquire
    // ... critical section ...
}   // lock released automatically here
```

## `const`-correctness
- Mark methods that don't modify state as `const`.
- Pass large objects by `const&`.
- Interviewers **notice** this — it signals production-quality thinking.

## `std::optional<T>` — nullable return without pointers
```cpp
std::optional<Ticket> park(const Vehicle& v) {
    // returns std::nullopt if no spot available
}
```

---

# PART E — Concurrency Basics for LLD

Most LLD problems have a follow-up: *"What if multiple threads call this?"*

## The Problem: Data Races
Two threads writing to the same variable without synchronization → undefined behavior.

## The Fix: `std::mutex` + `std::lock_guard`
```cpp
class SpotManager {
    std::vector<Spot> spots;
    mutable std::mutex mtx;
public:
    std::optional<int> assignSpot(VehicleType type) {
        std::lock_guard<std::mutex> lock(mtx);
        for (auto& s : spots) {
            if (!s.occupied && s.canFit(type)) {
                s.assign();
                return s.id;
            }
        }
        return std::nullopt;
    }
};
```

## Granularity matters
- **Coarse lock** (one mutex for entire object) — simple, safe, but limits throughput.
- **Fine-grained lock** (per-spot, per-row) — better concurrency, more complex.
- **Reflex:** start coarse, mention *"for higher throughput, I'd use per-spot locks or a lock-free approach."*

## Other tools (mention if relevant)
- `std::shared_mutex` — multiple readers, one writer (`shared_lock` for reads, `unique_lock` for writes).
- `std::atomic<T>` — lock-free for simple counters/flags.
- `std::condition_variable` — producer-consumer / wait-notify pattern.
- **Thread pool** — don't create/destroy threads per request; reuse a pool.

---

# PART F — The LLD Problem-Solving Script (6 Steps)

Memorize this. Run it on **every** problem.

### Step 1 — Clarify & Scope (3–5 min)
Pin down 3–5 use cases. Ask: scale? single machine? in-memory or persisted? what's out of scope?

### Step 2 — Identify Entities
Nouns → classes. Verbs → methods. Variants → `enum class`.

### Step 3 — Define Relationships
For every pair: **composition** (`unique_ptr`, owns), **association** (raw ptr, uses), or **inheritance** (is-a, rare).

### Step 4 — Apply Patterns (the differentiator)
Pick from the 6 patterns. Always say **why** — *"pricing varies, so I'll use Strategy."*

### Step 5 — Class Skeletons + Key Methods (10–15 min)
Interfaces first → concretes. Show the 1–2 important method bodies; skip trivial getters.

### Step 6 — Edge Cases, Concurrency, Extensibility (5 min)
- Edge: empty/full, invalid input, duplicates.
- Concurrency: which shared state needs a mutex?
- Extensibility: *"Adding a new vehicle type only requires a new subclass + factory entry."*

---

# PART G — The Universal LLD Skeleton

Almost every LLD reduces to this shape:
```
Manager (Singleton-ish)  owns →  Entities (composition, unique_ptr)
        │
        ├── behavior that varies  → Strategy object (interface + inject)
        ├── object with lifecycle → State pattern (enum or state objects)
        ├── creation by type      → Factory (static create method)
        ├── one-to-many notify    → Observer (vector of listeners)
        └── shared mutable state  → std::mutex (lock_guard)
```

**Quick map from problem to pattern:**
| Problem signal | Pattern |
|---|---|
| "different pricing / sorting / matching" | **Strategy** |
| "create objects based on type" | **Factory** |
| "order goes through stages" | **State** |
| "notify users / services on change" | **Observer** |
| "optional add-ons / toppings" | **Decorator** |
| "only one instance globally" | **Singleton** |

---

# PART H — Common LLD Mistakes (avoid these)

- Coding before clarifying requirements.
- A "god class" doing everything (SRP violation).
- Deep inheritance where composition fits.
- No mention of concurrency or edge cases.
- Naming a pattern without justifying **why**.
- Using raw `new`/`delete` instead of smart pointers.
- Forgetting `virtual` destructor on a base class.
- Global mutable state without synchronization.

---

# LLD Quick Reflex Index (trigger → move)

- Behavior varies → **Strategy** (interface + inject).
- Create by type → **Factory** (returns `unique_ptr<Base>`).
- Object has lifecycle → **State** (enum / state objects).
- One change notifies many → **Observer** (subscribe + notify).
- Optional layers → **Decorator** (wrap same interface).
- Exactly one instance → **Singleton** (static local).
- Ownership → **`unique_ptr`** (default), `shared_ptr` (rare).
- Non-owning ref → raw pointer or reference.
- Shared mutable state → **`std::mutex`** + `lock_guard`.
- Justify every choice → **say the SOLID principle**.
- Extend without modifying → **OCP** (new subclass, no existing code changes).
