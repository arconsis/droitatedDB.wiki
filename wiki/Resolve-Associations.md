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

If we have a reference to one Album and we also want to have the related Artist, we can use the resolveAssociations from the EntityService:
```Java
public Artist getArtistFromAlbum(Album album) {
EntityService<Album> entityService = new EntityService<Album>(context, Album.class);
entityService.resolveAssociations(album);
entityService.close();
return album.getArtist();
}
```
The snippet above resolves all objects linked in the given object graph. If your object graph is big this operation can become expensive.
In this case we provide a second resolveAssociations method, which allows you to control the maximum depth to which the object graph should be resolved.
For example you only want to resolve the the direct relations from the given object you can provide a depth of 0 to the resolveAssocations method:

```Java
public Person getArtistFromAlbum(Album album) {
EntityService<Album> entityService = new EntityService<Album>(context, Album.class);
entityService.resolveAssociations(album, 0);
entityService.close();
return album.getArtist().getPerson();
}
```

**Note: We actually don't support bidirectional association, yet. But it's on our [Roadmap](Roadmap).**