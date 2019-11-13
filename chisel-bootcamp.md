## Chisel Bootcamp 관련 tool setup
https://github.com/freechipsproject/chisel-bootcamp <br>
(tested on Ubuntu-16.04)

### Install python (python 이 설치되지 않은 local machine의 경우)
reference : https://www.anaconda.com/download/ <br>
recommend to install python 3.x version

### Install jupyter
reference : https://github.com/freechipsproject/chisel-bootcamp#local-installation---maclinux
```
$ pip3 install --upgrade pip
$ pip3 install jupyter --ignore-installed
```
위 명령이 실행되지 않으면,
```
$ python3 -m pip install --upgrade pip
$ python3 -m pip install jupyter --ignore-installed
```

### Install Coursier
reference : http://coursier.github.io/coursier/1.1.0-SNAPSHOT/docs/quick-start-cli
```
$ curl -L -o coursier https://git.io/coursier &&
    chmod +x coursier &&
    ./coursier --help
```
```
$ ./coursier launch com.lihaoyi:ammonite_2.11.8:1.0.3
```
```
$ ./coursier fetch \
    org.apache.spark:spark-sql_2.11:1.6.1 \
    com.twitter:algebird-spark_2.11:0.12.0
/path/to/.cache/coursier/v1/https/repo1.maven.org/maven2/com/twitter/algebird-spark_2.11/0.12.0/algebird-spark_2.11-0.12.0.jar
/path/to/.cache/coursier/v1/https/repo1.maven.org/maven2/com/twitter/algebird-core_2.11/0.12.0/algebird-core_2.11-0.12.0.jar
/path/to/.cache/coursier/v1/https/repo1.maven.org/maven2/org/apache/hadoop/hadoop-annotations/2.2.0/hadoop-annotations-2.2.0.jar
/path/to/.cache/coursier/v1/https/repo1.maven.org/maven2/org/tukaani/xz/1.0/xz-1.0.jar
...
```
### Install a scala kernel for Jupyter
reference : http://almond-sh.github.io/almond/stable/docs/install
```
$ SCALA_VERSION=2.11.12 ALMOND_VERSION=0.1.7
$ coursier bootstrap \
    -i user -I user:sh.almond:scala-kernel-api_$SCALA_VERSION:$ALMOND_VERSION \
    sh.almond:scala-kernel_$SCALA_VERSION:$ALMOND_VERSION \
    -o almond
```
scala version 2.11.12 를 사용해야 함. 위 almond install guide에 있는 이후 버전의 2.12.7 버전 사용 시
Chisel compile error 발생
```
$ ./almond --install
```

### Chisel Bootcamp start
Clone Bootcamp repository and install the customization script. If you already have one, append this script to it.
```
git clone https://github.com/freechipsproject/chisel-bootcamp.git
cd chisel-bootcamp
mkdir -p ~/.jupyter/custom
cp source/custom.js ~/.jupyter/custom/custom.js
```

Execute jupyter notebook
```
jupyter notebook
```
