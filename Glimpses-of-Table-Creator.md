All the following borders use Box-Diagram ASCII characters. Few useful features of this TableCreator may include:

* [Border](https://github.com/Kinjalrk2k/TableCreator/wiki/Glimpses-of-Table-Creator#borders)
* [Printing Style](https://github.com/Kinjalrk2k/TableCreator/wiki/Glimpses-of-Table-Creator#printing-style)
* [Column Width](https://github.com/Kinjalrk2k/TableCreator/wiki/Glimpses-of-Table-Creator#column-width)
* [Easy position Handling](https://github.com/Kinjalrk2k/TableCreator/wiki/Glimpses-of-Table-Creator#easy-position-handling)
* [Print a 2D Array](https://github.com/Kinjalrk2k/TableCreator/wiki/Glimpses-of-Table-Creator#print-a-2d-array)
* [Table Cover](https://github.com/Kinjalrk2k/TableCreator/wiki/Glimpses-of-Table-Creator#table-cover)
* [Data Blocks](https://github.com/Kinjalrk2k/TableCreator/wiki/Glimpses-of-Table-Creator#data-blocks)

# Borders
Three types of borders have been used here, and the user can select any one of these to represent their table bordering style. These include:
* Standard Single borders
* Throughout Double borders
* External Double borders
These have been demonstrated below:

## Standard Single borders
These are just single lined borders throughout the table. All the cells are surrounded by single borders. This kind of border may be used for displaying a simple table. Look into the following image for better understanding. 

**Note**: The column length has not been kept uniform here.
![Standard Single Borders](https://user-images.githubusercontent.com/34955854/41429760-afe2c0e0-702b-11e8-8656-834977f104ae.png)

**ASCII usage:** The following ASCII characters (in decimal representation), has been used to generate the above table

179, 180, 191, 192, 193, 194, 195, 196, 197, 217 and 218

## Throughout Double borders
These are just double-lined borders throughout the table. All the cells are surrounded by double borders. This kind of border may be used for displaying one-lined information or can be used to emphasize a table. Look into the following image for better understanding. 

**Note**: The column length has not been kept uniform here.
![Throughout Double borders](https://user-images.githubusercontent.com/34955854/41429885-12730698-702c-11e8-8947-b27a64471267.png)

**ASCII usage:** The following ASCII characters (in decimal representation), has been used to generate the above table

185, 186, 187, 188, 200, 201, 202, 203, 204, 205 and 206

## External Double borders
These are just External double-lined borders throughout the table. That means all the internal borders are single but only the external border(all around the table) is double. All the cells in the corners and sides are surrounded by both double and single borders(depending upon their sides). This kind of border may be used for displaying one-lined information (As a single-rowed data with single borders in between) or can be used to emphasize a table, separating it using a thick external border. Look into the following image for better understanding. 

**Note**: The column length has not been kept uniform here.
![External Double borders](https://user-images.githubusercontent.com/34955854/41429917-33589896-702c-11e8-9922-e7fe946e8199.png)

**ASCII usage:** The following ASCII characters (in decimal representation), has been used to generate the above table

179, 180, 182, 186, 187, 188, 191, 192, 193, 194, 195, 196, 197, 199, 200, 201, 205, 207, 208 and 209

# Printing Style
Keeping in mind the ways to represent data, both printing row-wise and column-wise has been put up for making it useful over different kinds of data. However, it is advised to use only one style of printing for a definite table. Besides string values, It can even handle integer and float-point double precision values, as overloaded functions.


## Row-wise
The following image depicts data printed in a single row. More rows can be added easily. Also, a single data set can be printed on the desired row, by just specifying the rowid. 

![Row-wise printing](https://user-images.githubusercontent.com/34955854/41431167-c2e8233e-702f-11e8-9705-ae61246691be.png)

## Column-wise
The following image depicts data printed in a single column. More columns can be added easily. Also, a single data set can be printed on the desired column, by just specifying the colid.

![Column-wise printing](https://user-images.githubusercontent.com/34955854/41431346-436a2638-7030-11e8-9c1d-37d288e22515.png)

# Column Width
Calculating the column width manually may be tiresome. So a new function has been included to automatically calculate the column width to make the table look decent. When filling column-wise, the data set can be feed to the function the calculate the column width of that specific column. On the other hand, when filling row-wise, you can feed each data set of the rows, one-by-one into the function and calculate the required column width.

**Note:** The column width is the size of the largest data in the set +2(for left and right margin)

# Easy position Handling
Position handling has been made easy. Now its no need to calculate the position each time a table is printed. Now the position which is used to specify the start of the table is modified and retured as the position just at the end of the table. This new kind of position handling will be useful as, it will help to print the next table(or any other data) at appropriate position after the table.

# Print a 2D Array
Most of the times, 2D arrays in C++ are printed row-wise, line-by-line. But using Table Creator, you can draw borders between the elements of the 2D array. It is a dedicated package function(which actually evokes other functions inside it), which is easy to use. You just have to pass your 2D array into the function in order to print it. 

**Note:** Only Integers and float-point double precision values as elements of 2D arrays can be printed.

The following image depicts a float-point double precision 2D array been printed.

![Printing a 2D array of double](https://user-images.githubusercontent.com/34955854/41434482-815ac5ca-7039-11e8-9bc8-e607082625e2.png)

# Table Cover
An additional cover all around the table with two selectable border-style: Standard Single borders or Double borders. Also, the table cover helps you to put up a title (or a table name) to your table. The title is displayed above the first row(on the table cover border) and is left aligned. The following image illustrates a table cover to a table with a title

![Table Cover](https://user-images.githubusercontent.com/34955854/41496569-5110c842-7160-11e8-845c-e81f44b09b49.png)


# Data Blocks
Small Blocks of data can be easily displayed and emphasized using this feature. It will also help to separate different parts of the data at an ease. Just with a border around the data will help it differentiate from the rest of the environment. Just like Table Cover, Data Blocks also displays a title above the first row(on the border) and is left aligned. The following image illustrates a poem written in a data bloack with a title.

![Data Blocks](https://user-images.githubusercontent.com/34955854/41496436-eb9997c0-715d-11e8-9f4b-f7027bbf60a6.png)

[back to top](https://github.com/Kinjalrk2k/TableCreator/wiki/Glimpses-of-Table-Creator#----)