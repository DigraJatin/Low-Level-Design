# LLD Template — The Generic Playbook for Any Question

> Run this exact script for **every** LLD/OOD question. The problem changes; these steps never do. You're a C++ dev, so this is mostly naming the structure you already use.

---

## The 6-Step Script (run in order, narrate out loud)

### Step 1 — Clarify & Scope (3–5 min) — *never start coding*
Ask:
- **Core use cases?** Pin down 3–5. (Parking lot: park, exit+pay, find spot, pricing.)
- **Scale/constraints?** Single machine? Concurrent users? In-memory or persisted?
- **In vs out of scope?** Get agreement on a small MVP first.

> Write the agreed use cases down. Every class you create must serve one of them.

### Step 2 — Identify Entities (3–5 min)
- **Nouns → classes** (`ParkingLot`, `Spot`, `Vehicle`, `Ticket`)
- **Verbs → methods** (`park()`, `unpark()`, `calculateFee()`)
- **Variants → `enum class` or subclasses** (`VehicleType`, `SpotType`)

### Step 3 — Define Relationships (3–5 min)
For each pair, declare which one it is:
- **Composition** (owns; dies together): `ParkingLot` has-a `Floor` → `unique_ptr`
- **Association** (uses; independent life): `Ticket` references `Vehicle` → raw ptr/ref
- **Inheritance** (is-a): `Car` is-a `Vehicle` → use sparingly, prefer composition

Draw a quick box-and-arrow class diagram with multiplicity (1, *, 0..1).

### Step 4 — Apply Patterns Intentionally (the differentiator)
Always say *why*. These 6 cover ~90% of LLD:

| Pattern | Use when… | Typical use |
|---|---|---|
| **Strategy** | a behavior/algorithm is swappable | pricing, matching, eviction policy |
| **Factory** | creation depends on type/input | build `Vehicle`/`Spot` from a request |
| **State** | object has a lifecycle with rules | `Order` placed→paid→shipped; elevator |
| **Observer** | one change must notify many | notifications, event feeds |
| **Decorator** | add optional layered behavior | toppings, add-ons, middleware |
| **Singleton** | exactly one instance allowed | config, central manager |

> Know by name too: **Builder** (complex construction), **Command** (undo/queue actions), **Adapter** (wrap incompatible API), **Composite** (tree of parts).

### Step 5 — Class Skeletons + Key Methods (10–15 min)
Interfaces (abstract classes) first, then concretes. Show signatures + the 1–2 important method bodies — skip trivial getters.

### Step 6 — Edge Cases, Concurrency, Extensibility (5 min)
- **Edge:** empty/full, invalid input, duplicates, capacity limits.
- **Concurrency:** which shared state needs a lock? Prefer fine-grained `std::mutex` over a global lock.
- **Extensibility:** "Adding a new vehicle type / pricing rule only changes X." (Proves SOLID.)

---

## SOLID — one-liners to drop while designing
- **S**RP — one reason to change per class.
- **O**CP — extend via new subclass/strategy, don't modify existing code.
- **L**SP — a subtype must be usable wherever the base is.
- **I**SP — many small interfaces beat one fat one.
- **D**IP — depend on abstractions (interfaces), not concrete classes.

---

## C++-Specific Idioms (play to your strength)
- **Interface = abstract base class** (pure virtual + virtual destructor):
  ```cpp
  class PricingStrategy {
  public:
      virtual ~PricingStrategy() = default;
      virtual double price(int minutes) const = 0;
  };
  ```
- **Ownership signals intent:**
  - `std::unique_ptr<T>` → composition (sole owner)
  - `std::shared_ptr<T>` → shared ownership (use only when truly shared)
  - raw pointer / reference → non-owning association
- **RAII** for lifetime/resource safety; **`enum class`** for type-safe variants.
- Prefer **composition + strategy objects / `std::function`** over deep inheritance.
- Mention **`const`-correctness** and **rule of zero/five** — interviewers notice.

---

## The Universal Skeleton Shape (memorize this)
Almost every LLD reduces to:
```
Manager (Singleton-ish)  owns →  Entities (composition, unique_ptr)
        │
        ├── behavior that varies  → Strategy object
        ├── object with lifecycle → State pattern
        ├── creation by type      → Factory
        └── shared mutable state  → mutex
```

### Reusable example (Parking Lot)
```cpp
enum class VehicleType { Car, Bike, Truck };

class Vehicle {
    std::string plate; VehicleType type;
public:
    VehicleType getType() const;
};

class Spot {                               // lifecycle: free/occupied
    int id; VehicleType fits; bool occupied = false;
public:
    bool canFit(VehicleType) const;
    void assign(); void release();
};

class PricingStrategy {                    // Strategy
public:
    virtual ~PricingStrategy() = default;
    virtual double price(int minutes) const = 0;
};

class ParkingLot {                         // central manager
    std::vector<std::unique_ptr<Spot>> spots;   // composition
    std::unique_ptr<PricingStrategy> pricing;   // strategy
    std::mutex mtx;                              // concurrency
public:
    std::optional<Ticket> park(const Vehicle&); // find + assign spot
    double unpark(const Ticket&);               // release + price
};
```

---

## Common LLD Mistakes (avoid these)
- Coding before clarifying requirements.
- A "god class" doing everything (SRP violation).
- Inheritance where composition fits.
- No mention of concurrency or edge cases.
- Naming patterns without justifying them.

---

## Pre-Round Checklist (glance before you start)
- [ ] Clarified scope + wrote down 3–5 use cases
- [ ] Listed entities (nouns) and behaviors (verbs)
- [ ] Declared each relationship (composition/association/inheritance)
- [ ] Chose patterns + said why
- [ ] Wrote interfaces first, then classes
- [ ] Covered edge cases + concurrency
- [ ] Stated how to extend it

---

## Practice Targets (apply this template to each)
Parking Lot · Elevator · Vending Machine · BookMyShow · Splitwise · Rate Limiter · Logging Framework · LRU Cache · Snake & Ladder · Tic-Tac-Toe · Notification Service · Food Delivery.
