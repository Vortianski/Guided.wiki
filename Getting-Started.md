# Getting Started with Guided
Unlike many other guidebook mods, Guided stores all guidebook data on the client using resource packs.

To get started, create the `assets/<modid>/guided/` folder. This folder will contain all your guidebooks. To create your first guidebook, create a new folder with a lowercase identifier inside it.

> [!IMPORTANT]
> Book identifiers must contain only lowercase letters, numbers, underscores, hyphens and periods. Uppercase letters or unsupported symbols can prevent your guidebook from loading.

Create a `book.json` file inside your new folder. This file will define the properties of your guidebook.

Your resource pack should now have the following structure:
```text
assets/
└── <modid>/
    └── guided/
        └── book_id/
            └── book.json
```

Your next step is to configure your book using [Book Definition](https://github.com/Vortianski/Guided/wiki/Book-Definition) documentation.