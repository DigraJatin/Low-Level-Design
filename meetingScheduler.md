# Design: Meeting Scheduler System (C++)
This article provides a C++ implementation of a Meeting Scheduler system, covering core entities, services, and complexity analysis. This is a common interview question asked at companies like Google, Uber, and Amazon.

## 1. Core Entities

### TimeSlot Class
Represents a time interval with start and end times.

```cpp
#include <string>
#include <chrono>

class TimeSlot {
private:
    std::chrono::system_clock::time_point startTime;
    std::chrono::system_clock::time_point endTime;

public:
    explicit TimeSlot(std::chrono::system_clock::time_point start,
                     std::chrono::system_clock::time_point end)
        : startTime(start), endTime(end) {
        if (end <= start) {
            throw std::invalid_argument("End time must be after start time");
        }
    }

    const std::chrono::system_clock::time_point& getStartTime() const {
        return startTime;
    }

    const std::chrono::system_clock::time_point& getEndTime() const {
        return endTime;
    }

    // Check if this time slot overlaps with another
    bool overlaps(const TimeSlot& other) const {
        return startTime < other.endTime && endTime > other.startTime;
    }

    // Get duration in minutes
    long getDurationMinutes() const {
        auto duration = std::chrono::duration_cast<std::chrono::minutes>(endTime - startTime);
        return duration.count();
    }
};
```

### Meeting Class
Represents a meeting with participants, time slot, and metadata.

```cpp
#include <string>
#include <vector>
#include <chrono>

class Meeting {
private:
    std::string meetingId;
    std::string title;
    std::string organizerId;
    TimeSlot timeSlot;
    std::vector<std::string> participantIds;
    std::string roomId; // Optional, for room booking

public:
    Meeting(std::string id, std::string title, std::string organizerId,
           TimeSlot slot, std::vector<std::string> participants, std::string roomId = "")
        : meetingId(std::move(id)), title(std::move(title)),
          organizerId(std::move(organizerId)), timeSlot(std::move(slot)),
          participantIds(std::move(participants)), roomId(std::move(roomId)) {}

    const std::string& getMeetingId() const {
        return meetingId;
    }

    const std::string& getTitle() const {
        return title;
    }

    const std::string& getOrganizerId() const {
        return organizerId;
    }

    const TimeSlot& getTimeSlot() const {
        return timeSlot;
    }

    const std::vector<std::string>& getParticipantIds() const {
        return participantIds;
    }

    const std::string& getRoomId() const {
        return roomId;
    }
};
```

### User Class
Represents a user in the system.

```cpp
#include <string>

class User {
private:
    std::string userId;
    std::string name;
    std::string email;

public:
    explicit User(std::string id, std::string name, std::string email)
        : userId(std::move(id)), name(std::move(name)), email(std::move(email)) {}

    const std::string& getUserId() const {
        return userId;
    }

    const std::string& getName() const {
        return name;
    }

    const std::string& getEmail() const {
        return email;
    }
};
```

## 2. User Calendar (Repository)

Manages a user's calendar and their scheduled meetings.

```cpp
#include <unordered_map>
#include <memory>
#include <vector>

class UserCalendar {
private:
    std::string userId;
    // Key: meetingId, Value: unique_ptr to Meeting object
    // Stores all meetings for this user
    std::unordered_map<std::string, std::unique_ptr<Meeting>> meetings;

public:
    explicit UserCalendar(std::string id) : userId(std::move(id)) {}

    const std::string& getUserId() const {
        return userId;
    }

    // Add a meeting to the calendar
    bool addMeeting(std::unique_ptr<Meeting> meeting) {
        const std::string& id = meeting->getMeetingId();
        
        // Check for time conflicts with existing meetings
        if (hasTimeConflict(meeting->getTimeSlot())) {
            return false; // Time conflict
        }
        
        if (meetings.contains(id)) {
            return false; // Meeting already exists
        }
        
        meetings[id] = std::move(meeting);
        return true;
    }

    // Remove a meeting from the calendar
    bool removeMeeting(const std::string& meetingId) {
        return meetings.erase(meetingId) > 0;
    }

    // Get a specific meeting
    const Meeting* getMeeting(const std::string& meetingId) const {
        auto it = meetings.find(meetingId);
        return (it != meetings.end()) ? it->second.get() : nullptr;
    }

    // Get all meetings for this user
    const std::vector<Meeting> getAllMeetings() const {
        std::vector<Meeting> result;
        result.reserve(meetings.size());
        for (const auto& pair : meetings) {
            result.push_back(*pair.second);
        }
        return result;
    }

    // Check if a time slot conflicts with existing meetings
    bool hasTimeConflict(const TimeSlot& slot) const {
        for (const auto& pair : meetings) {
            if (pair.second->getTimeSlot().overlaps(slot)) {
                return true;
            }
        }
        return false;
    }

    // Get free time slots within a given range
    std::vector<TimeSlot> getFreeSlots(const TimeSlot& range) const {
        std::vector<TimeSlot> freeSlots;
        std::vector<TimeSlot> busySlots;
        
        // Collect all busy slots within the range
        for (const auto& pair : meetings) {
            const TimeSlot& meetingSlot = pair.second->getTimeSlot();
            if (meetingSlot.overlaps(range)) {
                busySlots.push_back(meetingSlot);
            }
        }
        
        // Sort busy slots by start time
        std::sort(busySlots.begin(), busySlots.end(),
            [](const TimeSlot& a, const TimeSlot& b) {
                return a.getStartTime() < b.getStartTime();
            });
        
        // Calculate free slots between busy slots
        auto currentStart = range.getStartTime();
        for (const auto& busy : busySlots) {
            if (currentStart < busy.getStartTime()) {
                freeSlots.emplace_back(currentStart, busy.getStartTime());
            }
            currentStart = std::max(currentStart, busy.getEndTime());
        }
        
        // Add free slot after last busy slot
        if (currentStart < range.getEndTime()) {
            freeSlots.emplace_back(currentStart, range.getEndTime());
        }
        
        return freeSlots;
    }
};
```

## 3. Meeting Scheduler Service

Core business logic for scheduling meetings and finding common available slots.

```cpp
#include <unordered_map>
#include <memory>
#include <vector>
#include <optional>
#include <algorithm>

class MeetingSchedulerService {
private:
    // Key: userId, Value: UserCalendar
    std::unordered_map<std::string, std::unique_ptr<UserCalendar>> userCalendars;
    
    // Key: meetingId, Value: Meeting
    std::unordered_map<std::string, std::unique_ptr<Meeting>> allMeetings;

public:
    // Register a user in the system
    bool registerUser(std::unique_ptr<User> user) {
        const std::string& id = user->getUserId();
        if (userCalendars.contains(id)) {
            return false;
        }
        userCalendars[id] = std::make_unique<UserCalendar>(id);
        return true;
    }

    // Schedule a meeting
    std::optional<std::string> scheduleMeeting(Meeting meeting) {
        const std::string& meetingId = meeting.getMeetingId();
        const std::string& organizerId = meeting.getOrganizerId();
        const auto& participants = meeting.getParticipantIds();
        
        // Check if organizer exists
        if (!userCalendars.contains(organizerId)) {
            return std::nullopt;
        }
        
        // Check if all participants exist
        for (const auto& participantId : participants) {
            if (!userCalendars.contains(participantId)) {
                return std::nullopt;
            }
        }
        
        // Check for time conflicts with all participants
        const TimeSlot& slot = meeting.getTimeSlot();
        for (const auto& participantId : participants) {
            if (userCalendars[participantId]->hasTimeConflict(slot)) {
                return std::nullopt; // Conflict found
            }
        }
        
        // Add meeting to all participants' calendars
        auto meetingPtr = std::make_unique<Meeting>(std::move(meeting));
        for (const auto& participantId : participants) {
            auto meetingCopy = std::make_unique<Meeting>(*meetingPtr);
            userCalendars[participantId]->addMeeting(std::move(meetingCopy));
        }
        
        // Store the meeting
        allMeetings[meetingId] = std::move(meetingPtr);
        return meetingId;
    }

    // Cancel a meeting
    bool cancelMeeting(const std::string& meetingId) {
        auto it = allMeetings.find(meetingId);
        if (it == allMeetings.end()) {
            return false;
        }
        
        const Meeting* meeting = it->second.get();
        const auto& participants = meeting->getParticipantIds();
        
        // Remove from all participants' calendars
        for (const auto& participantId : participants) {
            userCalendars[participantId]->removeMeeting(meetingId);
        }
        
        // Remove from global meeting list
        allMeetings.erase(it);
        return true;
    }

    // Find common available time slots for multiple users
    std::vector<TimeSlot> findCommonAvailableSlots(
        const std::vector<std::string>& userIds,
        const TimeSlot& range,
        long minDurationMinutes) const {
        
        if (userIds.empty()) {
            return {};
        }
        
        // Get free slots for the first user
        auto commonSlots = userCalendars.at(userIds[0])->getFreeSlots(range);
        
        // Intersect with free slots of other users
        for (size_t i = 1; i < userIds.size(); ++i) {
            const auto& userSlots = userCalendars.at(userIds[i])->getFreeSlots(range);
            commonSlots = intersectTimeSlots(commonSlots, userSlots);
        }
        
        // Filter by minimum duration
        std::vector<TimeSlot> result;
        for (const auto& slot : commonSlots) {
            if (slot.getDurationMinutes() >= minDurationMinutes) {
                result.push_back(slot);
            }
        }
        
        return result;
    }

    // Get a user's calendar
    const UserCalendar* getUserCalendar(const std::string& userId) const {
        auto it = userCalendars.find(userId);
        return (it != userCalendars.end()) ? it->second.get() : nullptr;
    }

private:
    // Helper: Intersect two lists of time slots
    std::vector<TimeSlot> intersectTimeSlots(
        const std::vector<TimeSlot>& slots1,
        const std::vector<TimeSlot>& slots2) const {
        
        std::vector<TimeSlot> result;
        size_t i = 0, j = 0;
        
        while (i < slots1.size() && j < slots2.size()) {
            const TimeSlot& s1 = slots1[i];
            const TimeSlot& s2 = slots2[j];
            
            if (s1.overlaps(s2)) {
                auto start = std::max(s1.getStartTime(), s2.getStartTime());
                auto end = std::min(s1.getEndTime(), s2.getEndTime());
                if (start < end) {
                    result.emplace_back(start, end);
                }
            }
            
            if (s1.getEndTime() <= s2.getEndTime()) {
                ++i;
            } else {
                ++j;
            }
        }
        
        return result;
    }
};
```

## 4. API Layer (Controller)

Provides a clean interface for the meeting scheduler system.

```cpp
#include <string>
#include <vector>
#include <optional>

class MeetingController {
private:
    MeetingSchedulerService& service;

public:
    explicit MeetingController(MeetingSchedulerService& svc) : service(svc) {}

    std::optional<std::string> scheduleMeeting(Meeting meeting) {
        return service.scheduleMeeting(std::move(meeting));
    }

    bool cancelMeeting(const std::string& meetingId) {
        return service.cancelMeeting(meetingId);
    }

    std::vector<TimeSlot> findCommonAvailableSlots(
        const std::vector<std::string>& userIds,
        const TimeSlot& range,
        long minDurationMinutes) const {
        return service.findCommonAvailableSlots(userIds, range, minDurationMinutes);
    }

    bool registerUser(User user) {
        return service.registerUser(std::make_unique<User>(std::move(user)));
    }
};
```

## 5. Example Usage

```cpp
#include <iostream>
#include <chrono>

int main() {
    MeetingSchedulerService service;
    MeetingController controller(service);

    // Register users
    controller.registerUser(User("U1", "Alice", "alice@example.com"));
    controller.registerUser(User("U2", "Bob", "bob@example.com"));
    controller.registerUser(User("U3", "Charlie", "charlie@example.com"));

    // Define time slots (using current time as reference)
    auto now = std::chrono::system_clock::now();
    auto oneHourLater = now + std::chrono::hours(1);
    auto twoHoursLater = now + std::chrono::hours(2);
    auto threeHoursLater = now + std::chrono::hours(3);

    // Schedule a meeting between Alice and Bob
    TimeSlot slot1(now, oneHourLater);
    Meeting meeting1("M1", "Team Standup", "U1", slot1, {"U1", "U2"});
    
    if (controller.scheduleMeeting(std::move(meeting1))) {
        std::cout << "Meeting M1 scheduled successfully\n";
    } else {
        std::cout << "Failed to schedule meeting M1\n";
    }

    // Try to schedule conflicting meeting for Bob
    TimeSlot slot2(now + std::chrono::minutes(30), twoHoursLater);
    Meeting meeting2("M2", "Code Review", "U2", slot2, {"U2", "U3"});
    
    if (controller.scheduleMeeting(std::move(meeting2))) {
        std::cout << "Meeting M2 scheduled successfully\n";
    } else {
        std::cout << "Failed to schedule meeting M2 (conflict)\n";
    }

    // Find common available slots for Alice, Bob, and Charlie
    TimeSlot searchRange(twoHoursLater, threeHoursLater);
    auto commonSlots = controller.findCommonAvailableSlots(
        {"U1", "U2", "U3"}, searchRange, 30);
    
    std::cout << "Found " << commonSlots.size() << " common available slots\n";

    return 0;
}
```

### Expected Output

```
Meeting M1 scheduled successfully
Failed to schedule meeting M2 (conflict)
Found 1 common available slots
```

## 6. Complexity Analysis

| Operation | Time Complexity | Details |
|-----------|-----------------|----------|
| scheduleMeeting | O(N * M) | N = number of participants, M = average meetings per participant (for conflict check) |
| cancelMeeting | O(N) | N = number of participants |
| findCommonAvailableSlots | O(K * M * log M) | K = number of users, M = average meetings per user, log M for sorting |
| registerUser | O(1) | Hash map insertion |
| addMeeting | O(M) | M = number of existing meetings (for conflict check) |
| getFreeSlots | O(M log M) | M = number of meetings (for sorting) |

Space Complexity: O(U * M), where U is the number of users and M is the average number of meetings per user.

## 7. Design Improvements (Interview Discussion)

- **Time Zone Support**: Add timezone information to TimeSlot and handle conversions between different timezones.
- **Recurring Meetings**: Support daily, weekly, monthly recurring meetings with recurrence rules.
- **Meeting Rooms**: Implement room booking system with room availability tracking.
- **Notifications**: Add notification system to alert participants of meeting changes.
- **Conflict Resolution**: Implement conflict resolution strategies (auto-reschedule, suggest alternatives).
- **Calendar Integration**: Integrate with external calendars (Google Calendar, Outlook) via APIs.
- **Optimization**: Use interval trees or segment trees for faster conflict detection (O(log N) instead of O(N)).
- **Distributed System**: For large scale, use sharding by user ID and distributed caching (Redis).
- **Event Sourcing**: Use event sourcing for meeting history and audit trails.
- **Caching**: Cache frequently accessed calendars and meeting data.

## 8. Design Patterns Used (LLD Perspective)

This implementation follows several well-known design patterns commonly used in Low-Level Design (LLD) interviews:

- **Repository Pattern**: `UserCalendar` acts as a repository that provides an abstraction over calendar data storage. It encapsulates the logic for storing, retrieving, and querying meetings.

- **Service Layer Pattern**: `MeetingSchedulerService` contains business logic for scheduling meetings and finding available slots. It orchestrates operations across multiple user calendars.

- **Controller/Facade Pattern**: `MeetingController` provides a simplified interface to the complex subsystem. It acts as a facade that delegates to the service layer.

- **Dependency Injection**: `MeetingController` receives `MeetingSchedulerService` via constructor injection. This promotes loose coupling and makes the code more testable.

- **Data Transfer Object (DTO)**: The `Meeting`, `User`, and `TimeSlot` classes are simple data carriers used to transfer data between layers.

- **Separation of Concerns**: Each class has a single, well-defined responsibility:
  - `TimeSlot`: Time interval representation
  - `Meeting`: Meeting data model
  - `User`: User data model
  - `UserCalendar`: Calendar management for a single user
  - `MeetingSchedulerService`: Business logic for scheduling
  - `MeetingController`: API/interface layer

- **Strategy Pattern (Implicit)**: The conflict detection algorithm could be swapped with different strategies (e.g., strict vs flexible).

## 9. C++ Concepts Explained

### `std::chrono` for Time Handling
```cpp
std::chrono::system_clock::time_point startTime;
```
**What it means**: Uses C++11 chrono library for type-safe time handling.

**Why use it**:
- **Type safety**: Prevents mixing different time units
- **Precision**: Supports nanosecond precision
- **Modern**: Preferred over C-style time functions

### Move Semantics with `std::move`
```cpp
meetings[id] = std::move(meeting);
```
**What it means**: Transfers ownership of the unique_ptr without copying.

**Why use it**:
- **Performance**: Avoids deep copying of Meeting objects
- **Ownership**: unique_ptr cannot be copied, only moved
- **Efficiency**: O(1) pointer transfer instead of O(n) copy

### `std::optional` for Optional Values
```cpp
std::optional<std::string> scheduleMeeting(Meeting meeting)
```
**What it means**: Returns a value that may or may not be present.

**Why use it**:
- **Clear intent**: Explicitly indicates success/failure
- **Type-safe**: Better than returning empty string or -1
- **Modern C++**: Preferred over sentinel values

### Algorithm: Time Slot Intersection
```cpp
std::vector<TimeSlot> intersectTimeSlots(...)
```
**What it means**: Merges two sorted lists of time slots to find overlaps.

**Why use it**:
- **Efficiency**: O(N + M) for two sorted lists
- **Two-pointer technique**: Classic algorithm for merging sorted data
- **Scalable**: Works well for finding common availability

### Const Correctness
```cpp
bool hasTimeConflict(const TimeSlot& slot) const
```
**What it means**: Function promises not to modify member variables.

**Why use it**:
- **Interface contract**: Tells callers the function is read-only
- **Thread safety**: Enables concurrent reads without locks
- **Compiler optimization**: Allows compiler optimizations

### Exception Handling
```cpp
if (end <= start) {
    throw std::invalid_argument("End time must be after start time");
}
```
**What it means**: Throws exception for invalid input.

**Why use it**:
- **Validation**: Ensures data integrity
- **Error handling**: Forces caller to handle invalid cases
- **Clear error messages**: Helps debugging

### Sorting with Custom Comparator
```cpp
std::sort(busySlots.begin(), busySlots.end(),
    [](const TimeSlot& a, const TimeSlot& b) {
        return a.getStartTime() < b.getStartTime();
    });
```
**What it means**: Sorts time slots by start time using lambda function.

**Why use it**:
- **Custom ordering**: Sorts by specific criteria
- **Lambda**: Concise inline function definition
- **Efficiency**: O(N log N) standard library sort

### Reserve for Vector Capacity
```cpp
result.reserve(meetings.size());
```
**What it means**: Pre-allocates memory to avoid reallocations.

**Why use it**:
- **Performance**: Avoids multiple reallocations
- **Single allocation**: Allocates exact needed capacity upfront
- **Best practice**: Recommended when final size is known
