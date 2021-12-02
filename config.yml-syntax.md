Note:
* 'local' is as the name describes, if you're running SpliceVault on your desktop/PC/server (where both the database and shiny server are co-hosted)
* 'shinyapps' is when this application is hosted on https://www.shinyapps.io/
* This uses the R [config](https://cran.r-project.org/web/packages/config/vignettes/introduction.html) package to identify the appropriate configuration depending on where the app is running

```json
default:
  dataconnection:
    dbname: 'missplicing'

local:
  dataconnection:
    host: 'localhost'
    port: 5432
    user: 'misspl_user'
    password: 'misspl_user'

shinyapps:
  dataconnection:
    host: '<ip/host>'
    port: <port>
    user: 'misspl_user'
    password: '<password>'
```