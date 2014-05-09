If you have queried data with a Content Resolver from your database and stored it in a cursor, you can convert the flattened data in the cursor to an Object Cursor containing POJOs.
This is only possible with cursors that were queried over a Content Resolver from a Content Provider derived by Base Content Provider.

### GetAll ##

Get all Elements contained in the Object Cursor. If the Object Cursor is empty an empty Collection will be returned.

In this example we have two Entities: an Artist and an Album. One Album has exactly one Artist, but an Artist may have multiple Albums. Now we want to get all Albums of an Artist.
First we construct the query and save it in a cursor. Then we convert this cursor into an Object Cursor so we can retrieve POJOs. Finally we want a Collection containing all Albums of an Artist, so we get all objects in the Object Cursor, close the cursor and return the Collection.

```Java
Cursor cursor = context.getContentResolver().query(BaseContentProvider.uri(DB.AlbumTable.TABLE_NAME), null, DB.AlbumTable.FK_ARTIST + "=?", new String[]{artists[0].getKey().toString()}, null);
ObjectCursor<Album> objects = CursorUtil.getObjectCursor(cursor);
List<Album> albums = (List<Album>) objects.getAll();
cursor.close();
return albums;
```