Objects:
 * Track:
      - Last Update Count, ThreeMonthCount, TotalCount, Artist, Album, Name, DoesLike (bool), ID (int), AddedOn(DateTime), WasEverInAPlaylist (bool)
 * ListenList -> List<int> ID's
 * Package (until we have a better name)
      - List<ListenList> ListenLists
      - ListenList -> BlackList


API:
      * MusicOrganizer ->
            Package Orginze(List<Track> tracks, Package package);

   
- 