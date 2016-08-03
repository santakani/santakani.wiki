This page introduces how images was uploaded, stored, managed and served.

## Database

### Parent

Columns: parent_type(string), parent_id(integer)

Build relationship with parent pages which the image is uploaded to. Parent can be null.

### Weight/Sort Order

Column name: weight

Data type: unsigned integer

Use this column to sort gallery in parent page:

* 0/NULL: ignored from gallery.
* > 0: sort by weight, larger weight images show at the beginning.

## File System

Imagick generates following image sizes:

File name  | Size        | Crop to square | Exist
-----------|-------------|----------------|--------
thumb      | 300x300px   | Yes            | Yes
largethumb | 600x600px   | Yes            | Depends (width >= 600px and height >= 600px)
small      | 300x300px   | No             | Depends (width > 300px or height > 300px)
medium     | 600x600px   | No             | Depends (width > 600px or height > 600px)
large      | 1200x1200px | No             | Depends (width > 1200px or height > 1200px)
full       | orginal size| No             | Yes

## PHP Model

## API

## JavaScript Model

## UI