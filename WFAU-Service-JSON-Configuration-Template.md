```json

AdqlResources:[{
    "name": "OSA",
    "Data": {
        "Schemas": [
            {
                "jdbcschema": "ATLASDR1.dbo",
                "adqlschema": "ATLASDR1",
                "metadata": {
                    "metadoc": "https://github.com/wfau/metadata/blob/master/metadocs/ATLASDR1_TablesSchema.xml",
                    "catalog": "ATLASDR1"
                }
        }],
        "Tables" : [
                     {
                         "jdbctable": "ATLASDR1.dbo.atlasSource",
                         "adqltable": "ATLASDR1.sources",
                         "metadata": {
                             "metadoc": "https://github.com/wfau/metadata/blob/master/metadocs/ATLASDR1_TablesSchema.xml",
                             "catalog": "ATLASDR1",
                             "tableid": "atlasSource"
                         }
        } ]

}],
"JdbcResources": [{
                 "datahost": "",
                 "datadata": "ATLASDR1",
                 "datauser": "",
                 "datapass": "",
                 "datacatalog": "*",
                 "datatype": "mssql",
                 "driver": "net.sourceforge.jtds.jdbc.Driver"
}],
"IvoaResources": [{
               
}],
"Metadata": {
                 "host": "bethany",
                 "database": "postgres",
                 "user": "",
                 "pass": "",
                 "url": "jdbc:postgresql://bethany/postgres",
                 "driver": "org.postgresql.Driver"
}
}]
```