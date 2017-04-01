Download PySpark v 2.1.0 from:
http://spark.apache.org/downloads.html

Extract results of spark-2.1.0-bin-hadoop2.7.tgz to your Applications folder.

Create blank text document called "start_spark.bash"

Paste below into document:

    #!/bin/bash
    if [[ $# -eq 0 ]] ; then
        echo 'Error: Please specify the work directory.'
        exit 0
    fi
    export SPARK_PATH=/Applications/spark-2.1.0-bin-hadoop2.7
    export PYSPARK_DRIVER_PYTHON="jupyter"
    export SPARK_LOCAL_IP="127.0.0.1"
    export PYSPARK_DRIVER_PYTHON_OPTS="notebook"
    export SPARK_HOME=/Applications/spark-2.1.0-bin-hadoop2.7
    export PYTHONPATH=$SPARK_HOME/python:$PYTHONPATH:$SPARK_HOME/python/lib/py4j-0.10.4-src.zip
    # Uncomment next line if the default python on your system is python3
    # export PYSPARK_PYTHON=python3
    cd "$1"
    $SPARK_PATH/bin/pyspark --master local[2]


From terminal run: "./start_spark.bash ."``

Note: make sure you only run one spark notebook at a time...