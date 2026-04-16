---
marp: true
theme: default
paginate: true
size: 16:9
---

# What We Have Learned：Data Flow
### Learned through a ToDo App

- SwiftUI UI is driven by **state**
- When data changes, the UI updates automatically
- Views communicate through **data flow**
- A simple ToDo app is enough to learn the core idea

> Manage data first, then let the UI respond

---

# Typical Data Flow in the ToDo App

1. User interacts with the UI
2. State changes
3. SwiftUI re-renders the view
4. The latest data appears on screen

```swift
struct TodoItem {
    var task: String
    var isDone: Bool
}
```

---

# Key Property Wrappers

## `@State`
Local state **owned** by a view

```swift
@State private var newTask = ""
```

## `@Binding`
Allows a **child view** to read and write **parent** state

```swift
@Binding var isDone: Bool
```

---

# Parent View and Child View
### A More Visual SwiftUI Example
```swift
struct ParentView: View {
    @State private var name = ""
    var body: some View {
        VStack(spacing: 20) {
            Text("Your name is: \(name)")
            ChildView(name: $name)
        }
    }
}
struct ChildView: View {
    @Binding var name: String
    var body: some View {
        TextField("Enter your name", text: $name)
            .textFieldStyle(.roundedBorder)
    }
}
```

---
# More Property Wrappers

## `@StateObject`
Used when a view **creates and owns** an observable object

## `@ObservedObject`
Used when a view **receives** an observable object from outside

> Rule:  
> The owner creates it with `@StateObject`  
> Other views use `@ObservedObject`

---
# Shared Data with ViewModel (1)

```swift
struct TodoItem: Identifiable {
    let id = UUID()
    var title: String
}
class TodoViewModel: ObservableObject {
    @Published var items: [TodoItem] = []
    func addItem(title: String) {
        guard !title.isEmpty else { return }
        items.append(TodoItem(title: title))
    }
}
```

- `ObservableObject` stores shared app data
- `@Published` tells SwiftUI the data **may be** changed
- The UI updates automatically
---

# Shared Data with ViewModel (2)
```swift
struct ParentView: View {
    @StateObject private var viewModel = CounterViewModel()

    var body: some View {
        VStack(spacing: 20) {
             List(viewModel.items) { item in
                Text(item.title)
            }
            ChildView(viewModel: viewModel)
        }
        .padding()
    }
}
```
- The parent creates the object with @StateObject.
- The child receives it with @ObservedObject.

---

# Shared Data with ViewModel (3)

```swift
struct ChildView: View {
    @ObservedObject var viewModel: TodoViewModel
    @State private var newTitle = ""

    var body: some View {
        VStack {
            TextField("Enter a task", text: $newTitle)
                .textFieldStyle(.roundedBorder)

            Button("Add Task") {
                viewModel.addItem(title: newTitle)
                newTitle = ""
            }
        }
    }
}
```
- Q: newTitle is @State or @Binding?
---

# Why ViewModel Matters

- Keeps data logic out of the view
- Makes code easier to read
- Makes the app easier to scale
- Supports a cleaner MVVM structure

> The view displays data  
> The view model manages data

---

# Core SwiftUI Idea

## Traditional UI
- Change data
- Manually refresh the screen

## SwiftUI
- Data is the source of truth
- The view is a result of data
- State change leads to UI change

---

# Single Source of Truth

In a ToDo app:

- The task list should come from one main data source
- Different views **should not** store separate copies
- All updates should point back to the same state

> One source of truth makes UI predictable

---

# Conclusion
## Common Confusions
- `@State` vs `@Binding`
- `@StateObject` vs `@ObservedObject`
- State stored in too many places
## Who owns the data?
- If a view owns the data → use `@State` or `@StateObject`
- If a view only uses the data → use `@Binding` or `@ObservedObject`

> Ownership decides the wrapper

