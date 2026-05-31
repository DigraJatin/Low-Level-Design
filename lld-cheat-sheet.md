# LLD Cheat Sheet — Pattern → Trigger → C++ Skeleton

> Glanceable card. See the trigger → reach for the pattern → write the skeleton.

---

## Strategy — "behavior/algorithm is swappable"

**Trigger:** pricing, sorting, matching, eviction, discount rules — anything where the *how* varies.

```cpp
class PricingStrategy {
public:
    virtual ~PricingStrategy() = default;
    virtual double calculate(int minutes) const = 0;
};

class HourlyPricing : public PricingStrategy {
public:
    double calculate(int minutes) const override { return (minutes / 60.0) * 10.0; }
};

// Usage: manager holds std::unique_ptr<PricingStrategy> — swap anytime.
```

---

## Factory — "creation depends on type/input"

**Trigger:** "create a Vehicle/Spot/Payment based on a type enum or string."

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

// Usage: auto v = VehicleFactory::create(VehicleType::Car);
```

---

## State — "object has a lifecycle with transition rules"

**Trigger:** order (placed→paid→shipped→delivered), elevator (idle→moving→stopped), vending machine.

```cpp
class OrderState {
public:
    virtual ~OrderState() = default;
    virtual void pay(Order& order) = 0;
    virtual void ship(Order& order) = 0;
    virtual std::string name() const = 0;
};

class PlacedState : public OrderState {
public:
    void pay(Order& order) override { order.setState(std::make_unique<PaidState>()); }
    void ship(Order& order) override { throw std::runtime_error("Can't ship unpaid order"); }
    std::string name() const override { return "Placed"; }
};

// Order holds std::unique_ptr<OrderState> state; methods delegate to state->pay(*this);
```

---

## Observer — "one event must notify many listeners"

**Trigger:** notifications, event feeds, "when X happens, update Y and Z."

```cpp
class Observer {
public:
    virtual ~Observer() = default;
    virtual void onEvent(const Event& e) = 0;
};

class EventBus {
    std::vector<Observer*> listeners;  // non-owning
public:
    void subscribe(Observer* obs) { listeners.push_back(obs); }
    void publish(const Event& e) {
        for (auto* obs : listeners) obs->onEvent(e);
    }
};

// Usage: emailService and smsService both implement Observer, subscribe to EventBus.
```

---

## Decorator — "add optional layered behavior"

**Trigger:** toppings on coffee, add-ons, middleware, wrapping with extra features.

```cpp
class Beverage {
public:
    virtual ~Beverage() = default;
    virtual double cost() const = 0;
    virtual std::string description() const = 0;
};

class Espresso : public Beverage {
public:
    double cost() const override { return 3.0; }
    std::string description() const override { return "Espresso"; }
};

class MilkDecorator : public Beverage {
    std::unique_ptr<Beverage> base;
public:
    MilkDecorator(std::unique_ptr<Beverage> b) : base(std::move(b)) {}
    double cost() const override { return base->cost() + 0.5; }
    std::string description() const override { return base->description() + " + Milk"; }
};

// Usage: auto drink = std::make_unique<MilkDecorator>(std::make_unique<Espresso>());
```

---

## Singleton — "exactly one instance"

**Trigger:** config manager, parking lot manager, central registry, logger.

```cpp
class ParkingLotManager {
    ParkingLotManager() = default;
public:
    ParkingLotManager(const ParkingLotManager&) = delete;
    ParkingLotManager& operator=(const ParkingLotManager&) = delete;

    static ParkingLotManager& instance() {
        static ParkingLotManager inst;  // thread-safe in C++11+
        return inst;
    }

    // methods...
};

// Usage: ParkingLotManager::instance().park(vehicle);
```

---

## Bonus Patterns (know by name, use when asked)

| Pattern | Trigger | One-liner |
|---|---|---|
| **Builder** | Complex object with many optional params | Chain `.setX().setY().build()` instead of a 10-param constructor |
| **Command** | Undo/redo, queue actions, macro recording | Wrap each action in a command object with `execute()` / `undo()` |
| **Adapter** | Wrap an incompatible API to match your interface | `class NewPaymentAdapter : public PaymentGateway { OldAPI& old; }` |
| **Composite** | Tree of parts (file system, menu, org chart) | `Component` base; `Leaf` and `Composite` both inherit; composite holds `vector<Component*>` |
| **Iterator** | Custom traversal over a collection | `class Iterator { bool hasNext(); T next(); }` — rarely needed in C++ (use STL iterators) |

---

## Concurrency Cheat Sheet

| Situation | Reach for | C++ |
|---|---|---|
| One shared resource, multiple threads | Mutex | `std::mutex` + `std::lock_guard` |
| Multiple readers, rare writers | Read-write lock | `std::shared_mutex` + `std::shared_lock` / `std::unique_lock` |
| Producer-consumer | Condition variable | `std::condition_variable` + `std::mutex` |
| Atomic counter / flag | Atomic | `std::atomic<int>` |
| Thread-safe singleton | Static local | `static T inst;` (C++11 guarantees thread safety) |

```cpp
// Most common pattern in LLD interviews:
class SpotManager {
    std::mutex mtx;
    std::vector<Spot> spots;
public:
    std::optional<int> assignSpot(VehicleType type) {
        std::lock_guard<std::mutex> lock(mtx);
        for (auto& s : spots) {
            if (!s.occupied && s.canFit(type)) {
                s.occupy();
                return s.id;
            }
        }
        return std::nullopt;  // lot full
    }
};
```

---

## Quick Decision Table

| Interview says... | You reach for... |
|---|---|
| "Multiple pricing / discount rules" | Strategy |
| "Create objects based on type" | Factory |
| "Object has states with transitions" | State |
| "Notify multiple things on change" | Observer |
| "Add optional features/layers" | Decorator |
| "One global instance" | Singleton |
| "Complex object construction" | Builder |
| "Undo / queue actions" | Command |
| "Wrap legacy/external API" | Adapter |
| "Tree structure (files, menus)" | Composite |
| "Shared mutable state" | Mutex |
| "Read-heavy shared state" | shared_mutex |
