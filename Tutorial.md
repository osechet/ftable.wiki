Note: This page is a copy of the page from kenai.com. Most of the information are not valid anymore.

# How to use the library

This page quickly explains how to get the library and how to use it in your application.

## Get the library

The Improved Table with Formatting library is managed using [http://maven.apache.org/](Maven). 

### Maven projects

If your project is also managed with Maven, add the following in your `pom.xml` file or in your `settings.xml` file:
```
<repository>
    <id>ftable-releases</id>
    <name>FTable Maven 2 Repository</name>
    <url>http://kenai.com/svn/ftable~maven/releases/</url>
</repository>
```

### Others projects

If you are not using Maven, you can download the snapshots directly from the [http://kenai.com/svn/ftable~maven/releases/net/druppi/ftable-core/](repository) and the releases from the [http://kenai.com/projects/ftable/downloads](Download) section.

## Usage

### Code

Here is an example showing how to change the appearance of a table.
```
FTable table = new FTable();
... // initialize the table and associate the model

// First we get the table's FormatManager
FormatManager formatManager = table.getFormatManager();

// Then we create a first CellFormat, that defines a green background.
CellFormat f1 = formatManager.getCellFormat(null, null, null, null, new Color(224, 255, 224));
// The CellFormat is associated with the 3rd row: all the cell of this row will have a green background
formatManager.setRowFormat(3, f1);

// We create a second CellFormat, changing the text alignment
CellFormat f2 = formatManager.getCellFormat(Alignment.RIGHT, null, null, null, null);
// The 2nd CellFormat is associated with the first column
formatManager.setColumnFormat(1, f2);

// The last CellFormat changes the background color to red
CellFormat f3= formatManager.getCellFormat(null, null, null, null, new Color(255, 224, 224));
// The 3rd CellFormat is associated with all the cells that match the given condition.
formatManager.setConditionFormat(new Condition() {

    @Override
    public boolean matches(final FTable table, final int rowIndex, final int columnIndex) {
        return table.getModel().getValueAt(rowIndex, columnIndex) == null;
    }
}, f3);
```

### CellsFormatForm

The `CellsFormatForm` is a panel that can be associated to a JTable in order to let the user changes the cell formatting. 
[[image:CellsFormatForm-number.png]]

To associate the panel to a table, use the `initFrom()` method. The panel will be updated using the table's formatting properties.
```
FTable table;
... // Initialize the table
CellsFormatForm panel = new CellsFormatForm();
... // Add the panel to a container

panel.initFrom(table);
... // Show the panel
```
