It takes a few seconds to get the SDC framework to work. A few choices are available.

# Use configuration based initialization
1. Add the following code to your app.config or web.config file. Example (using LocalDB):
`<configuration>`
  `<appSettings>`
    `<add key="GlobalDataSource" value="Data Source=(LocalDB)\v11.0;AttachDBFilename=<somefile>;Integrated Security=True;" />`
  `</appSettings>`
`</configuration>`
2. Install the NuGet package or add reference to the System.Data.Generic framework.
3. Within your method, use the following code to retrieve a POCO object:
`var Car = DataSource.Current.ExecuteObject<Car>(DataSource.PrepareSql(@"SELECT TOP 1 * FROM Car"));`

It's simple. It's quick. And it performs well.