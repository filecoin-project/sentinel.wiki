> Explore the Sentinel data with Grafana or a DB Client

Use [**Grafana Explore**](https://protocollabs.grafana.net/explore) for one-off queries and explorations over the data.

https://protocollabs.grafana.net/explore

Some interesting queries to try out: https://github.com/filecoin-project/sentinel/wiki/Interesting-Sentinel-Queries

The explore view has access to ALL of the datasources. In order to see Sentinel-specific data, we have two databases of interest.
1. `Sentinel Mainnet TimescaleDB` is our production database. It is newer and has a lot of historical data to bootstrap still. It will be most stable for queries over time.
2. `Sentinel Space Race TimescaleDB` is our staging database. It is where we test changes about to be deployed and has MUCH more data available right now.

You can adjust the database in this list here:
![Data source selector in grafana](https://user-images.githubusercontent.com/58871/97597714-0f0f9880-19fe-11eb-9321-8d993f58b748.png)

The easiest way to explore data is by changing to the "Table View" and Edit Raw SQL.

"Table view" allows your data to not have any requirements around timestamps and can show raw results. If you're interested in graphing the data, you can use "Time Series" but with stronger requirements on your results for the graph to work.

The query builder can help many who aren't familiar with SQL but has some quirks which can cause annoyance. I've prepared a few interesting queries that you can play with at https://github.com/filecoin-project/sentinel/wiki/Interesting-Sentinel-Queries within the RAW SQL editor view if you're interested. Or you can play around with the query builder and see what sort of trouble you can get in there.

![](https://user-images.githubusercontent.com/58871/97597786-22226880-19fe-11eb-880e-60108eac1ec0.png)
![](https://user-images.githubusercontent.com/58871/97597794-23539580-19fe-11eb-9550-faa28e106676.png)
![](https://user-images.githubusercontent.com/58871/97597796-23539580-19fe-11eb-9bc2-3ad372a9117a.png)

## Alternative: Use a Database Client

Altern Postgres DB underneath Sentinel, you should have a database client. There are graphical clients as well as CLI-based clients. The choice should not impact your experience with the DB and can be safely explored. The instructions below assume you will work with TablePlus.

### Postgres Client suggestions
- [TablePlus](https://tableplus.com/) is cross-platform, open source, and very easy to work with. Free version is limited to two panes open at once, but fully featured otherwise.
- [pgAdmin](https://www.pgadmin.org/) is an advanced client built as a locally running webapp. It is also cross-platform and open source but NOT for the feint-of-heart. Use this software only if you know what you're doing and don't mind reading documentation. Exposes quite a lot of the Postgres internals (including some graphs for monitoring connections and activity).

### Setting up your DB Connection
1. With TablePlus downloaded, installed, and started; Click "New Connection" at the bottom.
2. Select "PostgreSQL", click "Create", and complete the form with your DB connection info:
  - "Name" should be memorable for which DB you are configuring.
  - "Host", "Port", "Database", "Username", "Password", and "SSL Mode" are provided by your Sentinel admin.
  - "Port" default is '5432'
3. Click "Test" to validate your settings work. Once you're satisfied that the settings are as desired, click "Connect". If everything worked, you should see a pane on the left with items in it from the database.
4. Congrats!

### Running a simple query
1. The pane on the left lists all of the objects within the default schema "public". (Note the dropdown showing "public" in the bottom of the left pane. This need not be adjusted, but if you're not seeing the objects you expected to see, check that the schema is set to "public".)
2. Collapse the "Functions" header. You don't really need to interact with these.
3. Underneath, you'll see "Tables" which includes the list of all tables on the database with names which describe their relationship to the Filecoin domain.
4. At the top left of the window, you'll see a grouping of buttons which include a "SQL" option. This allows custom queries to be executed against the database. When we click that, it'll open a new workspace with a text editor and a few buttons around the middle of the screen.
5. Enter the following query in the text editor and click "Run Current": `SELECT * FROM block_headers LIMIT 1;`
6. A single result should appear underneath the editor. HOORAY! FIRST SENTINEL QUERY!

