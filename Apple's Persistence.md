---
marp: true
theme: default
paginate: true
size: 16:9
---

# Understanding Apple's Persistence Frameworks
### Learned through a ToDo App

---

# Data Persistence in a Local App
### Storing ToDo Data on the Device

- Local persistence means saving data **on the user's device**
- The data can still be available after the app is closed or restarted
- In a ToDo app, local persistence is useful for:
  - saving tasks
  - keeping completion status
  - restoring the task list next time

> Without persistence, app data disappears when the app stops running

---

# Common Ways to Persist Data in SwiftUI
## `UserDefaults`
- Good for small and simple data
- Example: settings, flags, simple preferences

## JSON
- It is useful for storing **custom structured data** like ToDo App
## `SwiftData` / `Core Data`
- Better for structured app data
- Suitable for task lists, notes, and larger local datasets

---

# UserDefaults
### A Simple Way to Store Small Local Data

- `UserDefaults` is used to save **small pieces of data locally**
- The data remains available after the app restarts
- It is best for:
  - app settings
  - user preferences
  - simple flags
  - small text or numbers

> It is not designed for large or complex structured data

---

# How UserDefaults Works

## Save data

```swift
UserDefaults.standard.set("Tom", forKey: "username")
UserDefaults.standard.set(true, forKey: "isLoggedIn")

```
## Load data

```swift
let username = UserDefaults.standard.string(forKey: "username")
let isLoggedIn = UserDefaults.standard.bool(forKey: "isLoggedIn")
```
---

# Store Data with JSON
### A Good Choice for Structured Local Data

- encode Swift objects into JSON
- save the JSON data locally
- decode JSON data to Swift objects
- load it when the app starts

> JSON is more flexible than `UserDefaults` for custom model data

---

# Basic JSON Save and Load

## Model

```swift
struct TodoItem: Codable {
    var task: String
    var isDone: Bool
}
```
## Save and Load

```swift
let encoder = JSONEncoder()
let data = try? encoder.encode(items)
UserDefaults.standard.set(data, forKey: "todo_items")
// or creat a json file
let savedData = UserDefaults.standard.data(forKey: "todo_items")
let decodedItems = try? JSONDecoder().decode([TodoItem].self, from: savedData ?? Data())
```
---
# Core Data
## What is Core Data?
- Apple’s long-established persistence framework
- More mature and widely used in older apps
- Supports more advanced data management
- Requires more setup and more concepts
## Best for
- complex apps
- large projects
- existing apps already built with Core Data
---
# Core Data Setup Example
```swift
@main
struct MyApp: App {
    let persistenceController = PersistenceController.shared

    var body: some Scene {
        WindowGroup {
            TodoListView()
                .environment(
                    \.managedObjectContext,
                    persistenceController.container.viewContext
                )
        }
    }
}
```
- the app provides a managed object context
- views use that context to read and save data
---
# Core Data in the TodoListView
```swift
@Environment(\.managedObjectContext) private var viewContext
@FetchRequest(sortDescriptors: [])
private var items: FetchedResults<TodoItem> //load from core data
//...
Button("Add Task") {
    let newItem = TodoItem(context: viewContext)
    newItem.title = "New Task"
    newItem.isDone = false
    try? viewContext.save() //save to local core data
}
```
- @FetchRequest loads saved data
- viewContext.save() writes changes to storage
---
# SwiftData

## What is SwiftData?

- A modern Apple framework for local persistence
- Designed to work naturally with Swift and SwiftUI
- Uses a cleaner and more declarative style
- Easier for beginners to learn

## Best for
- new projects
- SwiftUI-based apps
---
# SwiftData Model Example

```swift
import SwiftData

@Model
class TodoItem {
    var title: String
    var isDone: Bool
    init(title: String, isDone: Bool = false) {
        self.title = title
        self.isDone = isDone
    }
}
```
- @Model tells SwiftData to persist this type
- Each TodoItem can be stored locally
- The code looks close to normal Swift

---
# Can `@Model` Be a Struct?

## The answer
- `@Model` should be used with a **class**
- It is **not** meant for a `struct`

## Why?
- A SwiftData model needs **identity**
- `class` is a **reference type**
- `struct` is a **value type**

> SwiftData tracks model objects as reference-based data
---
# SwiftData in the App
```swift
@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            TodoListView()
        }
        .modelContainer(for: TodoItem.self)
    }
}

```
- modelContainer sets up storage

---
# SwiftData Example: Add a Task
- modelContext lets us insert or delete data
- @Query loads saved items into the view
```swift
// in the TodoListView
@Environment(\.modelContext) private var context
@Query private var items: [TodoItem]
// ...
@State private var newTitle = ""
Button("Add Task") {
    let item = TodoItem(title: newTitle)
    context.insert(item) //insert a new item into local storage
    newTitle = ""
}
// saved items appear in the list
List(items) { item in
    Text(item.title)
} //the UI updates automatically
```
