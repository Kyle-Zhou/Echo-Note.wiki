# Figma Prototypes

![image](https://github.com/user-attachments/assets/2b6079df-47b0-4767-9ae8-58db8a4d2222)

# High-Level Component Diagram

![image](https://github.com/user-attachments/assets/e09063c6-5ced-4e01-a75d-293ad32d47a1)


# Class Diagrams

```mermaid
classDiagram
    
%%    ViewItem "1" <-- "1" ViewItemModel
%%    ViewItem "1" --> "1" ItemController

%%    ViewFolder "1" <-- "1" ViewFolderModel
%%    ViewFolder "1" --> "1" FolderController
    
    ViewItemModel "*" <.. "*" ItemModel
    
    ViewFolderModel "*" <.. "*" FolderModel
    
    FolderController "*" --> "1" FolderModel
    
    ItemController "*" --> "*" ItemModel

    FolderModel "1" --> "1" IPersistenceFolder
    FolderModel *-- Folder 
    
    ItemModel "1" --> "1" IPersistenceItem
    ItemModel *-- Item

    IPersistenceItem "1" <|.. "1" SupaBaseClient
%%    IPersistenceItem --> Item
    
    IPersistenceFolder "1" <|.. "1" SupaBaseClient
%%    IPersistenceFolder --> Folder

    ISubscriber "1" <|.. "1" ViewItemModel
    ISubscriber "1" <|.. "1" ViewFolderModel
    ISubscriber "*" <.. "*" IPublisher
    
    IPublisher <|.. FolderModel
    IPublisher <|.. ItemModel
    
    class ViewItemModel["ViewItemModel: Presentation Layer"] {
        -ItemModel model
        +update()
    }

    class ViewFolderModel["ViewFolderModel: Presentation Layer"] {
        -FolderModel model
        +update()
    }

    class ItemController["ItemController: Business Layer"] {
        +List~ItemModel~ itemModels
        +invoke(ItemControllerEvent,...)
        +attach(ItemModel)
        +getItemModel(Long) ItemModel
    }

    class FolderController["FolderController: Business Layer"] {
        +FolderModel folderModel
        +invoke(FolderControllerEvent,...)
    }

    class ItemModel["ItemModel: Business Layer"] {
        +List~Item~ items
        +Long folderId
        -IPersistenceItem persistence
        +init()
        +add(String, JsonElement)
        +get(Long) Item
        +moveIn(Item)
        +changeTitle(Long,String)
        +changeSummary(Long,JsonElement)
        +del(Long)
    }

    class FolderModel["FolderModel: Business Layer"] {
        +List~Folder~ folders
        -IPersistenceFolder persistence
        +init()
        +add(String, String?)
        +changeTitle(Long,String)
        +changeDescription(Long,String?)
        +del(Long)
    }
    
    class Item["Item: Persistence Layer"] {
        +Long id
        +Long folder_id
        +String title
        +JsonElement summary
        +LocalDateTime created_on
        +LocalDateTime updated_on
    }

    class Folder["Folder: Persistence Layer"] {
        +Long id
        +UUID user_id
        +String title
        +String? description 
        +LocalDateTime created_on
        +LocalDateTime updated_on
    }
    
    class ISubscriber {
        <<Interface>>
        +update()
    }

    class IPublisher {
        <<Interface>>
        -List~ISubscriber~ subscribers
        +notify()
        +subscribe(ISubscriber)
        +unsubscribe(ISubscriber)
    }

    class IPersistenceItem["IPersistenceItem: Persistence Layer"] {
        <<Interface>>
        +loadItems(Long) List~Item~
        +createItem(Long,String,JsonElement,LocalDateTime,LocalDateTime)
        +saveItem(Item)
        +deleteItem(Long)
    }

    class IPersistenceFolder["IPersistenceItem: Persistence Layer"] {
        <<Interface>>
        +loadFolders() List~Folder~
        +createFolder(String,String?,LocalDateTime,LocalDateTime)
        +saveFolder(Folder)
        +deleteFolder(Long)
    }

```

# Personas
**Persona 1: Sophia - The Struggling Note-Taker**
- Pain Points: Sophia finds it difficult to keep up with lectures, especially when the professor speaks quickly or covers a lot of material in a short time. She often misses key points and has trouble reviewing the content later because her notes are incomplete or disorganized.
- Goals: To have accurate, well-organized notes from every lecture without having to worry about writing everything down. She wants to focus on listening and engaging in class without stressing about capturing every detail.
- How our App Helps: The app allows Sophia to record lectures or upload audio, and then it transcribes and summarizes the content into concise, organized notes, making it easier for her to review and study.

**Persona 2: Jake - The Busy Student**
- Pain Points: Jake has a packed schedule between classes, work, and extracurricular activities. He often misses lectures or can't keep up with all the information in real time. His notes are rushed and lack structure.
- Goals: To have quick, easy access to organized lecture notes, allowing him to stay on top of his classes without spending too much time on note-taking. He needs a tool that helps him stay efficient and productive.
- How our App Helps: Jake can upload lecture recordings or record them on the go, and the app transcribes and summarizes the lecture into clear, concise notes, saving him time and ensuring he doesn’t fall behind.

**Persona 3: George - The Visual (Non-Traditional) Learner**
- Pain Points: George struggles with traditional note-taking because he prefers visual aids and diagrams over written text. He often finds himself distracted in class and has trouble focusing on the lecture while trying to take notes.
- Goals: To improve his understanding of lecture content by having structured notes that summarize key points, so he can focus on the in-class presentation and concepts rather than writing. 
- How our App Helps: George can record or upload his lectures, and the app provides him with summarized notes. He can also highlight key concepts and potentially add images or diagrams on his own to enhance his understanding.
