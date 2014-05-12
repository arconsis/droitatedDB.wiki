In this section we describe how to resolve an association with the EntityService.

Building onto the ObjectCurser example we have two @Entities: Artist and Album. In an Album is a @Relationship with one Artist:
```Java
public class Album {
//...
@Relationship
private Artist artist;
//...
}
```

If we have a reference to one Album and we also want to have the related Artist, we are using the resolveAssociations from the EntityService:
```Java
public Artist getArtistFromAlbum(Album album) {
EntityService<Album> entityService = new EntityService<Album>(context, Album.class);
entityService.resolveAssociations(album);
entityService.close();
return album.getArtist();
}
```

If we would have also a Relationship in the Artist Object, for example an Object Person. There is a resolveAssociations Method with two Parameters, the first for the Object the second for the maxDepth:

```Java
public Person getArtistFromAlbum(Album album) {
EntityService<Album> entityService = new EntityService<Album>(context, Album.class);
entityService.resolveAssociations(album, 2);
entityService.close();
return album.getArtist().getPerson();
}
```

**Note: We actually don't support bidirectional association, yet. But it's on our [Roadmap](Roadmap).**