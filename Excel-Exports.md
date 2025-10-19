You can create templates for custom excel exports, that are accessible to users with full access to user data. 

## Event exports

Currently you can only configure exports for a single event. There is a a static export to generate a matrix of all registrations for all events though, which is intended as an overview.

## Creating a template

Excel templates are configured in the `data/templates/excel` directory. You can add a new template by simply adding a new `.xlsx` file. All `.xlsx` files in this directory are discovered automatically without the need of a server restart.

```
app
├─ data
│  ├─ templates
│  │  ├─ excel
│  │  │  ├─ My_Excel_Template.xlsx
│  ├─ eventplanner.db
├─ eventplanner.jar
```


### Template Expressions

Templates are rendered using [FreeMarker](https://freemarker.apache.org/) expressions where each cell is treated as an individual template. 

Here are some examples for things you could render:
- `${event.name}` renders the events name
- `${event.start?datetime.iso?string("dd.MM.yyyy")}` renders the events start date in dd.MM.yyyy format
- `${(crew[0].user.fullName)!'no user found'}` renders the full name of the first user of the crew with a default


### Template variables and functions

Sometimes you want to define helper functions or variables in you template. You can use FreeMarkers `<#assign>` and. `<#function>` directives for this. These directives are also copied over to all following cells of your template, where cells are rendered left to right and top to bottom. So when defining a variable in the A1 cell, and a function in the B1 cell, you can use both in the A2 cell. Don't worry, this code will not appear in your rendered excel export. Directives are scoped to the sheet they appear in.

If you want you can use a dedicated sheet with name `<#template>` to declare some global directives that can be used in all sheets of your workbook. This sheet will also not appear in your rendered excel export.


## Rendering the crew list

You can simply render the crew list, by using the `row` template variable, that passes the currently rendered row index to your expression. For example you can render the nth users name by using a template like `${(crew["${row-2}"?eval].user.fullName)!}`, where `2` is the offset between the row index and your user index (i.g. when your list does not start in row 1). This can also be combined with an `<#assign>` to directly access the user:
```
<#assign i=row-8>
<#assign user=(crew[i]!{}).user!{}>
${user.lastName!}
```

If you don't want to duplicate the expressions x times, you can use `..` in a cell. The renderer will replace this with the value of the cell above. This is how you could render a simple list of your events crew:

|   | A                  | B                                   | C                                           |
|---|--------------------|-------------------------------------|---------------------------------------------|
| 1 | Crew List          |                                     |                                             |
| 2 | <#assign i=row-2>  | <#assign user=(crew[i]!{}).user!{}> | <#assign position=(crew[i]!{}).position!{}> |
| 3 | ${user.firstName!} | ${user.lastName!}                   | ${position.imoListRank!}                    |
| 4 | ..                 | ..                                  | ..                                          |
| 5 | ..                 | ..                                  | ..                                          |
| 6 | ..                 | ..                                  | ..                                          |
| 7 | ..                 | ..                                  | ..                                          |
| 8 | ..                 | ..                                  | ..                                          |

