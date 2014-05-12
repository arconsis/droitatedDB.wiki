If you have queried data with a ContentResolver from a BaseContentProvider derived ContentProvider, you can convert the flattened data in the cursor to an [ObjectCursor](http://arconsis.github.io/datarobot/com/arconsis/android/datarobot/cursor/ObjectCursor.html) containing POJOs. For converting a normal Cursor into an ObjectCursor you can use the CursorUtil class.

### GetAll ##

Get all Elements contained in the ObjectCursor. If the ObjectCursor is empty an empty Collection will be returned.

In this example we have two Entities: an Artist and an Album. One Album has exactly one Artist, but an Artist may have multiple Albums. Now we want to get all Albums of an Artist.
First we construct the query and save it in a cursor. Then we convert this cursor into an ObjectCursor so we can retrieve POJOs. Finally we want a Collection containing all Albums of an Artist, so we get all objects in the ObjectCursor, close the cursor and return the Collection.

```Java
Cursor cursor = context.getContentResolver().query(BaseContentProvider.uri(DB.AlbumTable.TABLE_NAME), null, DB.AlbumTable.FK_ARTIST + "=?", new String[]{artists[0].getKey().toString()}, null);
ObjectCursor<Album> objects = CursorUtil.getObjectCursor(cursor);
Collection<Album> albums = objects.getAll();
cursor.close();
return albums;
```

### GetCurrent ###
With the move Methods we can manually move the ObjectCurser to a specific position.
When we are in the position we want, we can get the current Object with the getCurrent Method.

Like in this example, we want the second-last Object. So we are moving the Cursor to the right position and get the Object at this position:

```Java
Cursor cursor = context.getContentResolver().query(BaseContentProvider.uri(DB.AlbumTable.TABLE_NAME), null, DB.AlbumTable.FK_ARTIST + "=?", new String[]{artists[0].getKey().toString()}, null);
ObjectCursor<Album> objects = CursorUtil.getObjectCursor(cursor);
objects.moveToLast();
objects.moveToPrevious();
Album album = objects.getCurrent();
cursor.close();
return album;
```  
   
   
**Explore the [JavaDoc](http://arconsis.github.io/datarobot) for all available Methods!**