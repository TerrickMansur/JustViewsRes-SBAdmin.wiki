The Table is a model you would use to represent a set of data in a Table 🤙🏼.

## Model
```Swift
    public struct Table: Codable {
        public let id: String
        public let name: String
        public let columns: [String]
        public let rows: [Row]
        public let actions: [IconedLink]

        // MARK: Component
        public var type: String = "table"
    }
```

## Screenshot

![Frame leaf file screenshot](https://raw.githubusercontent.com/wiki/TerrickMansur/JustViewsRes-SBAdmin/images/tableview.png)

## Usage

```Swift
    func renderIndex(_ req: Request) throws -> Future<View> {
        return Category.query(on: req).all().flatMap { categories in
            
            let rows: [JustViews.SBAdmin.Row] = categories
                .sorted { $0.category < $1.category }
                .compactMap { category in
                    guard let id = category.id else { return nil }
                    return JustViews.SBAdmin.Row(datas: ["\(id)", category.category])
                }
            
            
            let table = JustViews.SBAdmin.Table(
                id: "categories",
                name: "Categories",
                columns: [
                    "id",
                    "Category"
                ],
                rows: rows,
                actions: [
                    JustViews.SBAdmin.IconedLink(
                        fasIcon: "fas fa-trash-alt", link: Link(name: "#", alt: "Delete", url: "delete/category"))
                ]
            )

            let row1: [JustViews.SBAdmin.Grid.Container] = [
                .init(component: .table(table: table))
            ]

            let categoriesView = Dashboard.create(rows: [row1], tableIds: [table.id])

            return try req.view().render("categories", ["page": categoriesView])
        }.catchFlatMap { error in
            return try req.view().render("categories")
        }
    }
```

The code above first retrieves the models or data we want to display with the `table`. In this example it is the model `Category`. Once retrieved, we map the `Categories` to the model `JustViews.SBAdmin.Row`. This model array can be used to render the `table`. Next we create the `table` model itself, `JustViews.SBAdmin.Table`. With this model you can define the table `id`, `name`, `columns`, you can set the `rows` define before (you need to align how your rows data with the columns), and actions. Each action is defined with a `JustViews.SBAdmin.IconedLink`. Important to note also is that the first data in your rows, will be used to identify what item you are running the action on, so make sure this is the id of the model. 




