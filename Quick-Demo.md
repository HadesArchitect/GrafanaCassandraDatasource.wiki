If you want to try the datasource, please follow the easy steps of this quick demo:

# Prerequisites

* docker
* docker-compose

# Instructions

### 1. Download the repository using `git clone` (simple archive download will work too)

```
git clone https://github.com/HadesArchitect/GrafanaCassandraDatasource.git 
cd GrafanaCassandraDatasource/demo
```

**IMPORTANT** Switch to the `GrafanaCassandraDatasource/demo` folder as in the instruction above (notice `demo` subfolder)

### 2. Launch the project

```
docker-compose up -d
```

### 3. Wait for Cassandra to start, it may take a bit

Check the status with the command `docker-compose exec cassandra nodetool status | grep rack1`. As soon as the output looks like `UN  172.23.0.3 88.16 KiB ...` (UN means UP and NORMAL), you are good to go

### 4. Load sample data

`docker-compose exec cassandra cqlsh -u cassandra -p cassandra -f ./test_data.cql`

### 5. Add the datasource

Open the link [http://localhost:3000/datasources/new](http://localhost:3000/datasources/new) in the new tab, login using user `admin` password `admin` and select the **Apache Cassandra** datasource. In the new window, specify following details: host is `cassandra:9042`, others empty.

<img src="https://user-images.githubusercontent.com/1742301/108640067-fa1cb080-7497-11eb-8af1-562924bc72ad.png" width=500 />

Save and test!

### 6. Add the panel

Follow the link [http://localhost:3000/dashboard/new](http://localhost:3000/dashboard/new) and push the `Add new panel` button.

### 7. Add the first query using Query Configurator, the simplest way to query data

<img src="https://user-images.githubusercontent.com/1742301/108640284-0ead7880-7499-11eb-908d-cc40e4e49567.png" width=500 />

* Keyspace `test`
* Table `test`
* Time Column `created_at`
* Value Column `value`
* ID Column `id`
* ID Value `99051fe9-6a9c-46c2-b949-38ef78858dd0`

<img src="https://user-images.githubusercontent.com/1742301/108640434-dc504b00-7499-11eb-9448-b8c69baee4f9.png" width=500 />

### 8. Add the second query using Query Editor, the more powerful way to query data with direct access to CQL

First, press the `+ Query` button

<img src="https://user-images.githubusercontent.com/1742301/108640474-2e916c00-749a-11eb-9c2c-b2a9d14eed72.png" width=80 />

Then, switch the new query to the query editor mode pushing the `toggle text edit mode` button.

<img src="https://user-images.githubusercontent.com/1742301/108640510-67c9dc00-749a-11eb-8f4c-63e74e56ab51.png" width=150 />

In the `Raq CQL` field, specify the query:

```
SELECT id, CAST(value as double), created_at FROM test.test WHERE id IN (99051fe9-6a9c-46c2-b949-38ef78858dd1) AND created_at > $__timeFrom and created_at < $__timeTo
```

**That's it, you made it!**

<img src="https://user-images.githubusercontent.com/1742301/108640607-048c7980-749b-11eb-8ddb-e42163b1a878.png" width=500 />

### 9. Don't forget to clean up

Remove the running containers as soon as you don't need them

```
docker-compose kill
docker-compose down
```