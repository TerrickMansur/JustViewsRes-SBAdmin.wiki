The Table is the model you would use to display a set of data in a Table.

## Model
```Swift
    public struct Table: Codable {

        public let id: String
        public let name: String
        public let columns: [String]
        public let rows: [Row]
        public let actions: [IconedLink]

        // MARK: Component
        public let type: String = "table"
    }
```

## Screenshot

![Table leaf file screenshot](#)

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

The code above shows a controller function that will render a `View`, in the case, the dashboard page. The first line creates the `JustViews.SBAdmin.Frame` object with the required attributes. The second line create the page object, in this case the `Dashboard` page. Please look at the `JustView` README usage section [here](https://github.com/TerrickMansur/JustViews/blob/master/README.md) for explanation. Once the frame the page is created, you can render it. 

