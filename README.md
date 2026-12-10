# DataDisplay

A PHP class that renders a full CRUD table from a few chained calls: list, search, add, edit, view and delete, with Bootstrap modals and SweetAlert confirmations. I wrote it because I kept rebuilding the same admin table on every PHP project and wanted to describe it once instead.

It reads data either through Doctrine ORM or through a plain PHP class that returns rows.

## Requirements

- PHP 8.1+ (the options are enums)
- `phpoffice/phpspreadsheet` (installed with the package, used for Excel import)
- Doctrine ORM, if you use the Doctrine data source
- Bootstrap 5 or 3, SweetAlert 2 or 1, and jQuery DataTables loaded on the page

## Install

The repository is private, so add it as a VCS repository:

```json
{
    "repositories": [
        { "type": "vcs", "url": "git@github.com:Revaycolizer/data-display.git" }
    ],
    "require": {
        "revaycolizer/data-display": "^1.0"
    }
}
```

## Quick start

```php
use Revaycolizer\DataDisplay\DataDisplay;

$table = DataDisplay::create($entityManager, User::class);

$table
    ->valuesToSelect(['e.id', 'e.name', 'e.email'])
    ->columnToBeAdded(['name', 'email'])
    ->columnsToBeEdited(['name', 'email'])
    ->setAddPermission(true);

$table->handleRequest($_POST ?? []);          // add / edit / delete submissions
$table->renderDataTable($_GET['page'] ?? 1);  // prints the table and its modals
```

Call `handleRequest()` before `renderDataTable()` so the table already shows the change.

In Doctrine queries the main entity is aliased as `e`, so selects and conditions use `e.column`.

## Data sources

Doctrine is the default:

```php
$table = DataDisplay::create($entityManager, Product::class);
```

With a plain class, it calls the static method `all()` unless you name another one. Arguments go after a colon:

```php
use App\Types\DataSourceType;

$table = DataDisplay::create(null, Category::class, DataSourceType::CLASSES)
    ->setClassFetchDataFunction('active:2024,10');   // Category::active('2024', '10')
```

## Columns

`columnToBeAdded()` and `columnsToBeEdited()` take plain column names (shown as text inputs, label made from the name) or a config per column:

```php
$table->columnToBeAdded([
    'name'        => ['type' => 'input', 'input_type' => 'text', 'label' => 'Product name', 'required' => true],
    'price'       => ['type' => 'input', 'input_type' => 'number', 'step' => '0.01', 'min' => 0, 'label' => 'Price ($)'],
    'notes'       => ['type' => 'text-area', 'rows' => 3, 'label' => 'Notes'],
    'category_id' => [
        'type'        => 'select',
        'label'       => 'Category',
        'options'     => $categories,   // array of rows
        'value_field' => 'id',
        'label_field' => 'name',
    ],
]);
```

Choosing what the table shows:

```php
$table
    ->valuesToSelect(['e.id', 'e.name', 'e.price', 'c.name AS category_name'])
    ->valuesToRender(['name', 'price', 'category_name']);   // falls back to valuesToSelect
```

## Joins

```php
$table->tablesToJoin([
    ['table' => Category::class, 'alias' => 'c', 'on' => 'e.category_id = c.id'],
]);
```

These are left joins.

## Search

Each searchable column gets a field above the table. `operator` is `=` by default, or `LIKE`, or `BETWEEN` (the value is sent as `start,end`). `table` is the alias and defaults to `e`.

```php
$table->searchable([
    'e.name' => ['type' => 'input', 'label' => 'Name', 'column' => 'name', 'operator' => 'LIKE'],
    'c.id'   => [
        'type' => 'select', 'label' => 'Category', 'column' => 'id', 'table' => 'c',
        'options' => $categories, 'value_field' => 'id', 'label_field' => 'name',
    ],
]);
```

## Pagination

```php
$table->enablePagination(10);   // rows per page
```

## Buttons and modes

```php
use App\Types\Buttons;
use App\Types\ActionsButtonMode;
use App\Types\DataDisplayModes;
use App\Types\ViewSource;

$table
    ->setButtonsViewable([Buttons::VIEW, Buttons::EDIT])     // default: all four
    ->setActionsButtonMode(ActionsButtonMode::DROPDOWN)      // or DEFAULT for inline buttons
    ->setViewSource(ViewSource::MODAL)                       // or LINK
    ->setAddButtonLabel('New product');

// ViewSource::LINK opens setViewLink() + the row id, e.g. /products/view?id=12
$table->setViewSource(ViewSource::LINK)->setViewLink('/products/view?id=');

// Read-only table: no add, edit or delete buttons
$report = DataDisplay::create($entityManager, Order::class)
    ->setMode(DataDisplayModes::REPORT);
```

DataTables export buttons:

```php
$table->setDataTableButtons([
    'copy'   => true,
    'csv'    => true,
    'excel'  => ['title' => 'Products'],
    'pdf'    => ['title' => 'Products', 'orientation' => 'landscape', 'pageSize' => 'A4'],
    'print'  => true,
    'colvis' => ['text' => 'Columns'],
]);
```

If DataTables runs before the table is on the page, call `setDelayDataTable(true)`.

## Edit and delete only on some rows

The button shows only on rows that match. Comparisons are `=`, `!=`, `>` and `<`, and `group_operator` defaults to `AND`.

```php
$table->setDeleteButtonConditions([
    'conditions' => [
        ['field' => 'status', 'operator' => '=', 'value' => 'draft'],
        ['field' => 'total',  'operator' => '<', 'value' => 1000],
    ],
    'group_operator' => 'OR',
]);
```

With groups, each group is checked on its own and the results are combined with the top-level operator. This reads `(status = draft AND total < 1000) OR (owner_id = 7)`:

```php
$table->setEditButtonConditions([
    'groups' => [
        ['conditions' => [
            ['field' => 'status', 'operator' => '=', 'value' => 'draft'],
            ['field' => 'total',  'operator' => '<', 'value' => 1000],
        ]],
        ['conditions' => [
            ['field' => 'owner_id', 'operator' => '=', 'value' => 7],
        ]],
    ],
    'group_operator' => 'OR',
]);
```

Anything more complicated, use a callback:

```php
$table->setEditButtonConditionCallback(fn ($row) => $row['owner_id'] === $currentUserId);
$table->setDeleteButtonConditionCallback(fn ($row) => $row['total'] == 0);
```

## Extra columns and row transforms

```php
$table
    ->setRowDataTransformer(function ($row) {
        $row['total'] = $row['price'] * $row['quantity'];
        return $row;
    })
    ->addColumnBeforeActions('Stock', fn ($row) => $row['stock'] > 0 ? 'In stock' : 'Out')
    ->addColumnAfterActions(
        'Badge',
        fn ($row) => '<span class="badge bg-warning">Low</span>',
        raw: true,                                   // output HTML as-is
        visibleWhen: fn ($row) => $row['stock'] < 5
    );
```

Column output goes through `htmlspecialchars` unless you pass `raw: true`.

## Custom forms

Swap the generated add, edit or view form for your own markup:

```php
$table
    ->setCustomAddFormHeader('Add product')
    ->setCustomAddFormRenderer(function () {
        echo '<input name="name" class="form-control">';
    })
    ->setCustomEditFormRenderer(function () {
        // ids must be <tableId>_editModal<column> so the row values get filled in
        echo '<input id="dataTable_editModalname" name="name" class="form-control">';
    });
```

To send a form to your own endpoint instead of `handleRequest()`, use `setCustomAddAction('/products')` or `setCustomEditAction('/products/update')`. To keep posting to the same page but mark the request, `setAddAction()`, `setEditAction()` and `setDeleteAction()` add a hidden `action` field with the value you give.

Modal sizes come from `App\Types\DialogSizes` (`SMALL`, `LARGE`, `XLARGE`, `FULLSCREEN`):

```php
$table->setAddDialogSize(DialogSizes::LARGE)->setEditDialogSize(DialogSizes::LARGE);
```

## Excel import

Adds an import button and a downloadable template made from the column list:

```php
$table
    ->setImportColumns([
        ['name' => 'Name',  'type' => 'string',  'required' => true],
        ['name' => 'Email', 'type' => 'string',  'required' => true],
        ['name' => 'Age',   'type' => 'integer', 'required' => false],
    ])
    ->setImportTemplateName('staff.xlsx')         // optional
    ->setImportDownloadLabel('Download template') // optional
    ->setImportAction('ImportStaff');             // or setCustomImportAction('/staff/import')
```

## Bootstrap and SweetAlert versions

```php
use App\Types\BootStrap;
use App\Types\SweetAlert;

$table->setBootStrapVersion(BootStrap::V3)->setSweetAlertVersion(SweetAlert::V1);
```

The defaults are Bootstrap 5 and SweetAlert 2. Change the delete confirmation text with `setDeleteTitle()` and `setDeleteMessage()`.

## License

MIT
