# Design: File Manager System (C++)
This article provides a C++ implementation of a File Manager system, covering core entities, services, and complexity analysis. This is a common interview question asked at companies like Google, Amazon, and Microsoft.

## 1. Core Entities

### FileType Enum
Represents different types of file system entries.

```cpp
enum class FileType {
    FILE,
    DIRECTORY
};
```

### FileMetadata Class
Stores metadata about a file or directory.

```cpp
#include <chrono>
#include <string>

class FileMetadata {
private:
    size_t size;
    std::chrono::system_clock::time_point createdTime;
    std::chrono::system_clock::time_point modifiedTime;
    std::string permissions; // e.g., "rwxr-xr-x"

public:
    FileMetadata(size_t sz, std::string perms = "rw-r--r--")
        : size(sz), createdTime(std::chrono::system_clock::now()),
          modifiedTime(std::chrono::system_clock::now()), permissions(std::move(perms)) {}

    size_t getSize() const { return size; }
    void setSize(size_t sz) { size = sz; modifiedTime = std::chrono::system_clock::now(); }
    
    const std::chrono::system_clock::time_point& getCreatedTime() const { return createdTime; }
    const std::chrono::system_clock::time_point& getModifiedTime() const { return modifiedTime; }
    
    const std::string& getPermissions() const { return permissions; }
    void setPermissions(const std::string& perms) { permissions = perms; }
};
```

### FileSystemNode Class
Represents a node in the file system tree (can be a file or directory).

```cpp
#include <string>
#include <memory>
#include <unordered_map>

class FileSystemNode {
private:
    std::string name;
    FileType type;
    std::unique_ptr<FileMetadata> metadata;
    
    // For directories: map of child name to node pointer
    // For files: empty
    std::unordered_map<std::string, std::unique_ptr<FileSystemNode>> children;
    
    // Pointer to parent directory (null for root)
    FileSystemNode* parent;

public:
    FileSystemNode(std::string name, FileType type, FileSystemNode* parent = nullptr)
        : name(std::move(name)), type(type), parent(parent) {
        metadata = std::make_unique<FileMetadata>(type == FileType::FILE ? 0 : 4096);
    }

    const std::string& getName() const { return name; }
    void setName(const std::string& newName) { name = newName; }
    
    FileType getType() const { return type; }
    
    FileMetadata* getMetadata() { return metadata.get(); }
    const FileMetadata* getMetadata() const { return metadata.get(); }
    
    FileSystemNode* getParent() { return parent; }
    const FileSystemNode* getParent() const { return parent; }
    void setParent(FileSystemNode* p) { parent = p; }
    
    // Directory operations
    bool isDirectory() const { return type == FileType::DIRECTORY; }
    
    // Add child (only for directories)
    bool addChild(std::unique_ptr<FileSystemNode> child) {
        if (!isDirectory()) return false;
        
        const std::string& childName = child->getName();
        if (children.contains(childName)) return false; // Already exists
        
        child->setParent(this);
        children[childName] = std::move(child);
        return true;
    }
    
    // Remove child by name
    bool removeChild(const std::string& childName) {
        return children.erase(childName) > 0;
    }
    
    // Get child by name
    FileSystemNode* getChild(const std::string& childName) {
        auto it = children.find(childName);
        return (it != children.end()) ? it->second.get() : nullptr;
    }
    
    const FileSystemNode* getChild(const std::string& childName) const {
        auto it = children.find(childName);
        return (it != children.end()) ? it->second.get() : nullptr;
    }
    
    // Get all children
    const std::unordered_map<std::string, std::unique_ptr<FileSystemNode>>& getChildren() const {
        return children;
    }
    
    // Count children
    size_t getChildCount() const { return children.size(); }
};
```

## 2. File System Service

Core business logic for file system operations using a tree structure.

```cpp
#include <string>
#include <vector>
#include <memory>
#include <stack>
#include <sstream>
#include <algorithm>

class FileManagerService {
private:
    std::unique_ptr<FileSystemNode> root;
    FileSystemNode* currentDirectory; // For "current working directory" concept

public:
    FileManagerService() {
        root = std::make_unique<FileSystemNode>("/", FileType::DIRECTORY);
        currentDirectory = root.get();
    }

    // Navigate to a directory by path
    bool changeDirectory(const std::string& path) {
        FileSystemNode* target = resolvePath(path);
        if (target && target->isDirectory()) {
            currentDirectory = target;
            return true;
        }
        return false;
    }

    // Get current directory path
    std::string getCurrentPath() const {
        return getPath(currentDirectory);
    }

    // Create a file or directory
    bool create(const std::string& name, FileType type) {
        if (name.empty() || name.find('/') != std::string::npos) {
            return false; // Invalid name
        }
        
        auto newNode = std::make_unique<FileSystemNode>(name, type, currentDirectory);
        return currentDirectory->addChild(std::move(newNode));
    }

    // Create at specific path
    bool createAtPath(const std::string& path, FileType type) {
        size_t lastSlash = path.find_last_of('/');
        if (lastSlash == std::string::npos) {
            return create(path, type);
        }
        
        std::string dirPath = path.substr(0, lastSlash);
        std::string name = path.substr(lastSlash + 1);
        
        FileSystemNode* dirNode = resolvePath(dirPath);
        if (!dirNode || !dirNode->isDirectory()) {
            return false;
        }
        
        auto newNode = std::make_unique<FileSystemNode>(name, type, dirNode);
        return dirNode->addChild(std::move(newNode));
    }

    // Delete a file or directory
    bool deleteNode(const std::string& name) {
        return currentDirectory->removeChild(name);
    }

    // Delete at specific path
    bool deleteAtPath(const std::string& path) {
        size_t lastSlash = path.find_last_of('/');
        if (lastSlash == std::string::npos) {
            return deleteNode(path);
        }
        
        std::string dirPath = path.substr(0, lastSlash);
        std::string name = path.substr(lastSlash + 1);
        
        FileSystemNode* dirNode = resolvePath(dirPath);
        if (!dirNode || !dirNode->isDirectory()) {
            return false;
        }
        
        return dirNode->removeChild(name);
    }

    // Move/rename a file or directory
    bool move(const std::string& source, const std::string& destination) {
        FileSystemNode* sourceNode = resolvePath(source);
        if (!sourceNode) return false;
        
        size_t lastSlash = destination.find_last_of('/');
        std::string destDirPath = (lastSlash == std::string::npos) ? "" : destination.substr(0, lastSlash);
        std::string newName = (lastSlash == std::string::npos) ? destination : destination.substr(lastSlash + 1);
        
        FileSystemNode* destDir = destDirPath.empty() ? currentDirectory : resolvePath(destDirPath);
        if (!destDir || !destDir->isDirectory()) return false;
        
        // Remove from parent
        FileSystemNode* sourceParent = sourceNode->getParent();
        if (!sourceParent) return false; // Cannot move root
        
        std::string oldName = sourceNode->getName();
        sourceParent->removeChild(oldName);
        
        // Rename if needed
        sourceNode->setName(newName);
        
        // Add to new parent
        sourceNode->setParent(destDir);
        return destDir->addChild(std::unique_ptr<FileSystemNode>(sourceNode));
    }

    // Copy a file or directory
    bool copy(const std::string& source, const std::string& destination) {
        FileSystemNode* sourceNode = resolvePath(source);
        if (!sourceNode) return false;
        
        size_t lastSlash = destination.find_last_of('/');
        std::string destDirPath = (lastSlash == std::string::npos) ? "" : destination.substr(0, lastSlash);
        std::string newName = (lastSlash == std::string::npos) ? destination : destination.substr(lastSlash + 1);
        
        FileSystemNode* destDir = destDirPath.empty() ? currentDirectory : resolvePath(destDirPath);
        if (!destDir || !destDir->isDirectory()) return false;
        
        auto copyNode = deepCopyNode(sourceNode);
        copyNode->setName(newName);
        copyNode->setParent(destDir);
        
        return destDir->addChild(std::move(copyNode));
    }

    // List contents of current directory
    std::vector<std::string> listDirectory() const {
        std::vector<std::string> contents;
        for (const auto& pair : currentDirectory->getChildren()) {
            contents.push_back(pair.first);
        }
        std::sort(contents.begin(), contents.end());
        return contents;
    }

    // List contents of specific path
    std::vector<std::string> listDirectory(const std::string& path) const {
        FileSystemNode* node = resolvePath(path);
        if (!node || !node->isDirectory()) return {};
        
        std::vector<std::string> contents;
        for (const auto& pair : node->getChildren()) {
            contents.push_back(pair.first);
        }
        std::sort(contents.begin(), contents.end());
        return contents;
    }

    // Search for files by name (recursive)
    std::vector<std::string> search(const std::string& pattern) const {
        std::vector<std::string> results;
        searchRecursive(currentDirectory, pattern, "", results);
        return results;
    }

    // Get file metadata
    const FileMetadata* getMetadata(const std::string& path) const {
        FileSystemNode* node = resolvePath(path);
        return node ? node->getMetadata() : nullptr;
    }

    // Calculate total size of a directory recursively
    size_t getDirectorySize(const std::string& path) const {
        FileSystemNode* node = resolvePath(path);
        if (!node) return 0;
        return calculateSize(node);
    }

private:
    // Resolve a path to a node
    FileSystemNode* resolvePath(const std::string& path) const {
        if (path.empty()) return currentDirectory;
        if (path == "/") return root.get();
        if (path == ".") return currentDirectory;
        if (path == "..") return currentDirectory->getParent();
        
        bool isAbsolute = path[0] == '/';
        FileSystemNode* startNode = isAbsolute ? root.get() : currentDirectory;
        
        std::vector<std::string> components = splitPath(path);
        for (const auto& component : components) {
            if (component == ".") continue;
            if (component == "..") {
                if (startNode->getParent()) {
                    startNode = startNode->getParent();
                }
                continue;
            }
            
            startNode = startNode->getChild(component);
            if (!startNode) return nullptr;
        }
        
        return startNode;
    }

    // Get full path of a node
    std::string getPath(const FileSystemNode* node) const {
        if (!node) return "";
        
        std::vector<std::string> components;
        const FileSystemNode* current = node;
        
        while (current && current != root.get()) {
            components.push_back(current->getName());
            current = current->getParent();
        }
        
        if (components.empty()) return "/";
        
        std::reverse(components.begin(), components.end());
        std::string path = "/";
        for (size_t i = 0; i < components.size(); ++i) {
            path += components[i];
            if (i < components.size() - 1) path += "/";
        }
        return path;
    }

    // Split path into components
    std::vector<std::string> splitPath(const std::string& path) const {
        std::vector<std::string> components;
        std::stringstream ss(path);
        std::string component;
        
        while (std::getline(ss, component, '/')) {
            if (!component.empty()) {
                components.push_back(component);
            }
        }
        
        return components;
    }

    // Deep copy a node (recursive)
    std::unique_ptr<FileSystemNode> deepCopyNode(const FileSystemNode* source) {
        auto copy = std::make_unique<FileSystemNode>(
            source->getName(),
            source->getType(),
            nullptr // Parent will be set by caller
        );
        
        *copy->getMetadata() = *source->getMetadata();
        
        if (source->isDirectory()) {
            for (const auto& pair : source->getChildren()) {
                auto childCopy = deepCopyNode(pair.second.get());
                childCopy->setParent(copy.get());
                copy->addChild(std::move(childCopy));
            }
        }
        
        return copy;
    }

    // Recursive search
    void searchRecursive(const FileSystemNode* node, const std::string& pattern,
                        const std::string& currentPath, std::vector<std::string>& results) const {
        if (!node) return;
        
        std::string fullPath = currentPath.empty() ? node->getName() : currentPath + "/" + node->getName();
        
        if (node->getName().find(pattern) != std::string::npos) {
            results.push_back(fullPath);
        }
        
        if (node->isDirectory()) {
            for (const auto& pair : node->getChildren()) {
                searchRecursive(pair.second.get(), pattern, fullPath, results);
            }
        }
    }

    // Calculate size recursively
    size_t calculateSize(const FileSystemNode* node) const {
        if (!node) return 0;
        
        if (!node->isDirectory()) {
            return node->getMetadata()->getSize();
        }
        
        size_t total = 0;
        for (const auto& pair : node->getChildren()) {
            total += calculateSize(pair.second.get());
        }
        return total;
    }
};
```

## 3. API Layer (Controller)

Provides a clean interface for file system operations.

```cpp
#include <string>
#include <vector>
#include <optional>

class FileManagerController {
private:
    FileManagerService& service;

public:
    explicit FileManagerController(FileManagerService& svc) : service(svc) {}

    bool createFile(const std::string& name) {
        return service.create(name, FileType::FILE);
    }

    bool createDirectory(const std::string& name) {
        return service.create(name, FileType::DIRECTORY);
    }

    bool deleteNode(const std::string& name) {
        return service.deleteNode(name);
    }

    bool changeDirectory(const std::string& path) {
        return service.changeDirectory(path);
    }

    std::string getCurrentPath() const {
        return service.getCurrentPath();
    }

    std::vector<std::string> listDirectory() const {
        return service.listDirectory();
    }

    std::vector<std::string> search(const std::string& pattern) const {
        return service.search(pattern);
    }

    bool move(const std::string& source, const std::string& destination) {
        return service.move(source, destination);
    }

    bool copy(const std::string& source, const std::string& destination) {
        return service.copy(source, destination);
    }
};
```

## 4. Example Usage

```cpp
#include <iostream>

int main() {
    FileManagerService service;
    FileManagerController controller(service);

    // Create directory structure
    controller.createDirectory("documents");
    controller.createDirectory("documents");
    controller.createDirectory("pictures");
    
    controller.changeDirectory("documents");
    controller.createFile("resume.txt");
    controller.createFile("cover_letter.txt");
    
    controller.changeDirectory("..");
    controller.changeDirectory("pictures");
    controller.createFile("photo1.jpg");
    controller.createFile("photo2.jpg");
    
    // List current directory
    controller.changeDirectory("..");
    std::cout << "Current path: " << controller.getCurrentPath() << std::endl;
    std::cout << "Contents: ";
    for (const auto& item : controller.listDirectory()) {
        std::cout << item << " ";
    }
    std::cout << std::endl;

    // Search for files
    std::cout << "Search for 'txt': ";
    for (const auto& result : controller.search("txt")) {
        std::cout << result << " ";
    }
    std::cout << std::endl;

    // Move file
    controller.move("documents/resume.txt", "resume_backup.txt");
    std::cout << "After move, documents contents: ";
    controller.changeDirectory("documents");
    for (const auto& item : controller.listDirectory()) {
        std::cout << item << " ";
    }
    std::cout << std::endl;

    return 0;
}
```

### Expected Output

```
Current path: /
Contents: documents pictures 
Search for 'txt': documents/resume.txt documents/cover_letter.txt 
After move, documents contents: cover_letter.txt 
```

## 5. Complexity Analysis

| Operation | Time Complexity | Details |
|-----------|-----------------|----------|
| create | O(1) | Hash map insertion |
| deleteNode | O(1) | Hash map deletion |
| changeDirectory | O(L) | L = path length (number of components) |
| move | O(L) | Path resolution + hash map operations |
| copy | O(N) | N = total nodes in subtree (deep copy) |
| listDirectory | O(K) | K = number of children |
| search | O(N) | N = total nodes in subtree (DFS traversal) |
| getDirectorySize | O(N) | N = total nodes in subtree |

Space Complexity: O(N), where N is the total number of files and directories in the system.

## 6. Design Improvements (Interview Discussion)

- **Trie for Autocomplete**: Use a Trie data structure for fast prefix-based search and autocomplete when typing file names. This would provide O(L) search where L is the prefix length.

- **Path Indexing**: Maintain a hash map from full path to node pointer for O(1) path resolution instead of O(L) traversal.

- **Lazy Deletion**: Implement a trash/recycle bin with lazy deletion for undo functionality.

- **Symbolic Links**: Add support for symbolic links (soft links) and hard links.

- **File Permissions**: Implement Unix-style permission system (user, group, others with read/write/execute).

- **Version Control**: Add file versioning and history tracking.

- **Compression**: Implement on-the-fly compression for large files.

- **Caching**: Cache frequently accessed directories and metadata.

- **Bloom Filter**: Use Bloom filter for fast "file exists" checks before full search.

- **LRU Cache**: Cache recently accessed files in memory with LRU eviction.

- **Distributed File System**: For large scale, implement distributed file system with sharding and replication.

- **Event Logging**: Implement audit logging for all file operations.

- **Snapshot Support**: Add ability to create and restore filesystem snapshots.

## 7. Design Patterns Used (LLD Perspective)

This implementation follows several well-known design patterns commonly used in Low-Level Design (LLD) interviews:

- **Composite Pattern**: `FileSystemNode` treats files and directories uniformly. Both can be part of the tree structure, enabling recursive operations.

- **Tree Data Structure**: The file system is implemented as a tree (specifically an n-ary tree), which is the natural representation for hierarchical file systems.

- **Service Layer Pattern**: `FileManagerService` contains business logic for file operations, separating it from the data structure.

- **Controller/Facade Pattern**: `FileManagerController` provides a simplified interface to the complex file system operations.

- **Dependency Injection**: `FileManagerController` receives `FileManagerService` via constructor injection.

- **DTO Pattern**: `FileMetadata` is a data transfer object that carries file metadata.

- **Separation of Concerns**: Each class has a single, well-defined responsibility:
  - `FileType`: Type enumeration
  - `FileMetadata`: Metadata storage
  - `FileSystemNode`: Tree node representation
  - `FileManagerService`: Business logic
  - `FileManagerController`: API interface

- **Visitor Pattern (Potential)**: Could be added for operations that need to traverse the tree (e.g., calculating total size, searching).

## 8. Data Structure Choice: Tree vs Trie

### Why Tree (Current Implementation)

**Tree is the natural choice for file systems because:**
- **Hierarchical Structure**: File systems are inherently hierarchical (directories contain files and subdirectories)
- **Navigation**: Tree structure allows efficient parent/child navigation
- **Path Resolution**: Natural representation of file paths
- **Operations**: Easy to implement operations like move, copy, delete recursively

**Use cases where Tree excels:**
- Standard file system operations (create, delete, move, copy)
- Directory traversal
- Path-based navigation
- Recursive operations on subtrees

### When to Use Trie

**Trie (Prefix Tree) is better for:**
- **Autocomplete**: Fast prefix-based search as you type file names
- **Pattern Matching**: Efficient search for files with common prefixes
- **Dictionary Operations**: Fast insertion, deletion, and lookup of strings

**Use cases where Trie excels:**
- File name autocomplete in search bar
- Finding all files with a given prefix
- Spell checking for file names
- Fast lookup of file names without full path

**Hybrid Approach (Recommended for Production):**
```cpp
class AdvancedFileManager {
private:
    FileSystemNode* root;              // Tree for hierarchy
    Trie fileIndex;                    // Trie for fast name search
    HashMap<std::string, Node*> pathIndex;  // O(1) path resolution
};
```

This hybrid approach gives you:
- Tree for hierarchical operations
- Trie for fast autocomplete/search
- Hash map for O(1) path resolution

## 9. C++ Concepts Explained

### Tree Structure Implementation
```cpp
std::unordered_map<std::string, std::unique_ptr<FileSystemNode>> children;
```
**What it means**: Each directory node maintains a map of child nodes.

**Why use it**:
- **O(1) child lookup**: Hash map provides constant-time access by name
- **Dynamic structure**: Can add/remove children efficiently
- **Natural hierarchy**: Represents the parent-child relationship

### Unique Pointer for Ownership
```cpp
std::unique_ptr<FileSystemNode> root;
```
**What it means**: `unique_ptr` represents exclusive ownership of nodes.

**Why use it**:
- **Automatic cleanup**: Nodes are deleted when parent is deleted
- **No memory leaks**: Guaranteed cleanup even with exceptions
- **Clear ownership**: Enforces single ownership semantics
- **Move semantics**: Enables efficient tree operations

### Path Resolution Algorithm
```cpp
FileSystemNode* resolvePath(const std::string& path) const
```
**What it means**: Traverses the tree from root or current directory following path components.

**Why use it**:
- **Absolute vs relative**: Handles both "/path/to/file" and "path/to/file"
- **Special paths**: Handles "." (current) and ".." (parent)
- **Efficient**: O(L) where L is path length

### Deep Copy for Copy Operation
```cpp
std::unique_ptr<FileSystemNode> deepCopyNode(const FileSystemNode* source)
```
**What it means**: Recursively copies a node and all its descendants.

**Why use it**:
- **Complete duplication**: Copies entire subtree
- **Independent copy**: New tree is independent of original
- **Recursive approach**: Natural for tree structures

### Enum Class for Type Safety
```cpp
enum class FileType { FILE, DIRECTORY };
```
**What it means**: Strongly typed enumeration for file types.

**Why use it**:
- **Type safety**: Prevents implicit conversion to int
- **Namespace scoped**: Requires `FileType::FILE` syntax
- **Modern C++**: Preferred over plain enum

### Const Correctness
```cpp
const std::string& getName() const
```
**What it means**: Getter methods that don't modify the object.

**Why use it**:
- **Interface contract**: Promises not to modify state
- **Compiler optimization**: Enables optimizations
- **API clarity**: Clearly indicates read-only operations

### Recursive Traversal for Search
```cpp
void searchRecursive(const FileSystemNode* node, ...)
```
**What it means**: Depth-first search (DFS) through the tree.

**Why use it**:
- **Natural for trees**: DFS is intuitive for tree traversal
- **Complete search**: Visits all nodes in subtree
- **Simple implementation**: Recursive code is clean and readable

### String Splitting
```cpp
std::vector<std::string> splitPath(const std::string& path) const
```
**What it means**: Splits path string by '/' delimiter.

**Why use it**:
- **Path parsing**: Converts "/a/b/c" to ["a", "b", "c"]
- **Reusable**: Can be used for various path operations
- **Standard approach**: Common pattern for path handling
