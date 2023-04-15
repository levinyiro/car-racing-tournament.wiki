## Secret in API
https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets?view=aspnetcore-6.0&tabs=windows

secret:
https://itbackyard.com/how-to-manage-secrets-in-net-locally-and-on-github/
```sh
dotnet user-secrets init
dotnet user-secrets set connection_string "***"
```

## Consequences:
on azure api I had to add connection string to "application settings", not to the "connection strings" tab:

![Image](https://user-images.githubusercontent.com/44240562/230733649-80e2eda3-8bc0-431a-bf26-bde1209de264.png)

and in web I have to add this parameter with false value:
```SCM_DO_BUILD_DURING_DEPLOYMENT```: ```false```

![Image](https://user-images.githubusercontent.com/44240562/230733999-a9e578cf-aa3d-425b-88be-fd1ff33216ec.png)

and in general settings tab:
```pm2 serve /home/site/wwwroot --no-daemon --spa```

![Image](https://user-images.githubusercontent.com/44240562/230734040-689f039e-5767-4bc8-b758-29de238840cb.png)

## Drop tables and migrate
First run this to delete relations:
```sql
while(exists(select 1 from INFORMATION_SCHEMA.TABLE_CONSTRAINTS where CONSTRAINT_TYPE='FOREIGN KEY'))
begin
 declare @sql nvarchar(2000)
 SELECT TOP 1 @sql=('ALTER TABLE ' + TABLE_SCHEMA + '.[' + TABLE_NAME
 + '] DROP CONSTRAINT [' + CONSTRAINT_NAME + ']')
 FROM information_schema.table_constraints
 WHERE CONSTRAINT_TYPE = 'FOREIGN KEY'
 exec (@sql)
 PRINT @sql
end
```

After that run this one:
```sql
while(exists(select 1 from INFORMATION_SCHEMA.TABLES 
             where TABLE_NAME != '__MigrationHistory' 
             AND TABLE_TYPE = 'BASE TABLE'))
begin
 declare @sql nvarchar(2000)
 SELECT TOP 1 @sql=('DROP TABLE ' + TABLE_SCHEMA + '.[' + TABLE_NAME
 + ']')
 FROM INFORMATION_SCHEMA.TABLES
 WHERE TABLE_NAME != '__MigrationHistory' AND TABLE_TYPE = 'BASE TABLE'
exec (@sql)
 /* you dont need this line, it just shows what was executed */
 PRINT @sql
end
```
