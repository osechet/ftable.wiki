# Standard JTable

In a standard JTable, the cell rendering is done by the `TableCellRenderer` class. Each time a table renders a cell, it calls the `getCellRenderer(int, int)` method. This method first check if there is a renderer associated with the corresponding column (in the `TableColumn` instance). If not, it uses the renderer associated to the type of data in the column (using the `model.getColumnClass(column)` method).

This mechanism is quite powerful and works in a lot of situation. However, there are some limitations:
* First, everything is controlled by the columns. To define a common format for several cells of the same row is not so easy. 
* Then, the format is associated with the type of data. If the type of data can change or if the format is not dependent on the type, the developer needs to spend a lot of time to manage the situation. 
* At last, it can be long (and boring) to redefine a new renderer just to change a small thing such as the font style or the color.

# General idea

In standard spreadsheets such as Microsoft Excel or OpenOffice Calc, the formatting is managed on a per cell basis. It is not the data that is controlling the formatting: the formatting information is attached to the cell. Even if the data changes, the cell is rendered in the same way.
The purpose of the project is to provide such a mechanism, to easily program how to render the cells of table, but also to give the user a powerful interface to customize a table.
The mechanism is based on two main classes: `CellFormat` and `FormatManager`.

## CellFormat

The `CellFormat` class defines all the formatting properties that can be associated with a cell:
* the text alignment
* the font
* the text color
* the background color
* how to format the text (integer number, decimal number, date...)

The `CellFormat` instances are organized in a tree. Each instance has a parent (except the root) and inherits properties from it. The root defines the default properties.

The `CellFormat` class is not directly instanciable. The new instances are created by the `FormatManager` class.

## FormatManager

The `FormatManager` class stores all the defined `CellFormat`. An instance is attached to the table and is called in the `getCellRenderer(int, int)` method.

In order to reduce the memory usage, a `CellFormat` instance can be associated to a cell, a row or a column. The cell has a higher priority than the row and the row has a higher priority than the column.

The `FormatManager` can also associated `CellFormat` instances to conditions. For example, we can say that if a cell's value is less than 0, the background of the cell is red. 

The `FormatManager.getCellFormat()` method is used to create new instances of the `CellFormat` class. A new instance will be created only if no previously created instance with the exact same properties exists. This is used to reduce the memory usage.

In the `FormatManager` class, all the created `CellFormat` have the same parent, a root element that defines the default formatting.

## Comparison

To get a good idea about the FTable library's advantage, the easiest is to compare the code when using the standard JTable with its TableCellRenderer and when using the FTable.

Let's say I want a table with the following characteristics:
* the 3rd column's background is blue
* the 4th row's background is green
* all the cells whose value contains 1, are right-aligned.

Note: the data model is exactly the same in the two cases. You can use any instance of TableModel.

## Using the standard JTable

* Create a new TableCellRenderer class that draw a customized background
```
public class BackgroundRenderer extends DefaultTableCellRenderer {

    private Color background;

    public BackgroundRenderer(final Color background) {
        this.background = background;
    }

    public Component getTableCellRendererComponent(JTable table, Object value,
            boolean isSelected, boolean hasFocus, int row, int column) {
        Component component = super.getTableCellRendererComponent(table, value, isSelected, hasFocus, row, column);
        component.setBackground(background);
        return component;
    }
}
```

* Create a new TableCellRenderer class that align text to the right.
```
public class AlignmentRenderer extends DefaultTableCellRenderer {

    /** JLabel.LEFT, JLabel.CENTER or JLabel.RIGHT */
    private int alignment;

    public AlignmentRenderer(final int alignment) {
        this.alignment = alignment;
    }

    public Component getTableCellRendererComponent(JTable table, Object value,
            boolean isSelected, boolean hasFocus, int row, int column) {
        Component component = super.getTableCellRendererComponent(table, value, isSelected, hasFocus, row, column);
        if (component instanceof JLabel) {
            ((JLabel) component).setHorizontalAlignment(alignment);
        }
        return component;
    }
}
```

* Create your JTable
```
JTable table = new JTable(myModel);
```
* Create your renderers instances
```
// Blue background
BackgroundRenderer renderer1 = new BackgroundRenderer(new Color(224, 224, 255));
// Green background
BackgroundRenderer renderer2 = new BackgroundRenderer(new Color(224, 255, 224));
// Right alignment
AlignmentRenderer renderer3 = new AlignmentRenderer(JLabel.RIGHT);
```
* Associate the renderers to the table. 
```
final JTable table = new JTable(new Model()) {
    public TableCellRenderer getCellRenderer(int row, int column) {
        if (column == 2) {
            return renderer1;
        }
        if (row == 3) {
            return renderer2;
        }
        if (getModel().getValueAt(row, column).toString().indexOf("1") >= 0) {
            return renderer3;
        }
        return super.getCellRenderer(row, column);
    }
};
```
This solution (far to be clean) is the easiest and fastest. However, it is not very customizable. If you want to change the condition or add a new condition, you need to change a lot of things.
There are others solutions, cleaner and more powerful (using the decorator pattern) but you have to write a lot of code and most of the time they depend on a specific need or usage.

## Using the FTable library

* Create your FTable
```
FTable table = new FTable(myModel);
FormatManager formatManager = table.getFormatManager();
```
* Define your CellFormats
```
// Blue background
CellFormat format1 = formatManager.getCellFormat(null, null, null, null, new Color(224, 224, 255));
// Green background
CellFormat format2 = formatManager.getCellFormat(null, null, null, null, new Color(224, 255, 0));
// Right alignment
CellFormat format3 = formatManager.getCellFormat(Alignment.RIGHT, null, null, null, null);
```
* Associate the CellFormats to the table, using the specified conditions
```
formatManager.setColumnFormat(2, format1);
formatManager.setRowFormat(3, format2);
formatManager.setConditionFormat(new Condition() {

            @Override
            public boolean matches(final FTable table, final int rowIndex, final int columnIndex) {
                // Check if the string representation of the value contains "1"
                return table.getModel().getValueAt(rowIndex, columnIndex).toString().indexOf("1") >= 0;
            }
        }, format3);
```

That's all. We wrote less than with the standard JTable and if you want to change a condition or add a new one, only few lines of code must be changed. For example, now I want the 5th row to display the text in red:
```
// Red foreground
CellFormat format4 = formatManager.getCellFormat(null, null, null, new Color(255, 0, 0), null);
formatManager.setRowFormat(4, format4);
```
It's done. Now try to do it with the previous mechanism. It will be much more than two lines!

## Conclusion

The FTable library provides a very efficient way to customize the rendering of a table. It is fast, it is easy. Moreover, it's based on the default rendering mechanism. It means the behavior of the table is not changed by the library.
