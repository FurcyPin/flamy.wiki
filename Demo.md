**[HOME](Home)** > **[Demo](Demo)**

In this tutorial, we will use [a sample of server logs from the NASA (1995)](http://ita.ee.lbl.gov/html/contrib/NASA-HTTP.html),
and show how we can use Hive, Spark and Flamy to build a small ETL pipeline.

## Part 0. Starting the demo

First, download and install flamy [as explained here](Setup%20Guide), and make sure `FLAMY_HOME` is correctly set.
```
export FLAMY_HOME=<path/to/flamy/installation/dir>
```

Once ready, checkout [this repository](https://github.com/flaminem/flamy-demo):
```
git clone git@github.com:flaminem/flamy_demo.git
cd flamy_demo
```

start the demo:
```
./demo.sh
```

and type your first flamy command:
```
show tables
```

You should obtain the following result:
[![01_show_tables](https://github.com/flaminem/flamy-demo/raw/master/gifs/01_show_tables.gif)](https://asciinema.org/a/k2kMQOBx3PI7U0h2OQSKFjjP5)
*(you can click the image to get a video with better resolution)*

Once you are ready, we will start running some offline commands (no Hive cluster required) 
in the first part of this tutorial: 

## go to [Part 1](Demo%20Part%201)
