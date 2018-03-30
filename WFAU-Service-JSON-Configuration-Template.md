```json

"AdqlResources":[{
       "id": "vie0DohJ",
       "name": "OSA",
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
                 "id": "avASDeA0",
                 "name" : "OSA JDBC",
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

}]
```