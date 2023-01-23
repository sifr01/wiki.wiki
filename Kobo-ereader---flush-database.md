cp KoboReader.sqlite KoboReader.sqlite.orig
sqlite3
> .open KoboReader.sqlite
> .mode line
> select * from user;
> UPDATE "user" SET UserID ='';
> UPDATE "user" SET UserKey ='';
> UPDATE "user" SET UserDisplayName ='';
> UPDATE "user" SET UserEmail ='';
> UPDATE "user" SET ___DeviceID ='';
> UPDATE "user" SET HasMadePurchase ='';
> UPDATE "user" SET IsOneStoreAccount ='';
> UPDATE "user" SET RefreshToken ='';
> UPDATE "user" SET AuthToken ='';
> UPDATE "user" SET SyncContinuationToken ='';
> UPDATE "user" SET LibrarySyncType =' ';

