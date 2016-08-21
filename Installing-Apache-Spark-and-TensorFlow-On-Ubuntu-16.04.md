# Start with installing Java

To install Java, execute these commands

    $ sudo add-apt-repository ppa:webupd8team/java
    $ sudo apt-get update
    $ sudo apt-get install oracle-java8-installer
    $ sudo update-alternatives --config java

Copy the path of your choice of installation and then open **/etc/environment** using nano or vi or gedit or any other editor

    $ sudo nano /etc/environment

At the end of this file, add the following line

>JAVA_HOME="/usr/lib/jvm/java-8-oracle"

Save and exit the file and reload using

    $ source /etc/environment

To test the environment variable has been set

    $ echo $JAVA_HOME


# Install Apache Spark

Install _sbt_ which can be used to build the spark

    $ echo "deb https://dl.bintray.com/sbt/debian /" | sudo tee -a /etc/apt/sources.list.d/sbt.list
    $ sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 642AC823
    $ sudo apt-get update
    $ sudo apt-get install sbt


Install git as spark depends on git

   $ sudo apt-get install git


Download and build spark with _sbt_

    $ wget http://d3kbcqa49mib13.cloudfront.net/spark-2.0.0.tgz
    $ tar xvf spark-2.0.0.tgz
    $ ./build/sbt assembly

>NOTE: It took me a long time and eventually the build failed

So, followed these steps to install it using _maven_ . If you do not have _maven_ , install maven first

    $ sudo apt-get install maven

Followed by these steps

    $ export MAVEN_OPTS="-Xmx2g -XX:MaxPermSize=512M -XX:ReservedCodeCacheSize=512m"
    $ ./build/mvn -Pyarn -Phadoop-2.4 -Dhadoop.version=2.4.0 -DskipTests clean package

>NOTE: I prefer to move it under /opt

    $ sudo mv spark-1.5.0 /opt/

Add spark to the $PATH

    $ gedit ~/.bashrc

At the end of this file, add the following line

>export PATH=/opt/spark-1.5.0/bin/:$PATH


#Installing TensorFlow
Install PIP first

    $ sudo apt-get install python-pip python-dev


Followed these steps to install TensorFlow based on my Python version

      # Ubuntu/Linux 64-bit, CPU only, Python 2.7
      $ export TF_BINARY_URL=https://storage.googleapis.com/tensorflow/linux/cpu/tensorflow-0.10.0rc0-cp27-none- linux_x86_64.whl
      $ sudo pip install --upgrade $TF_BINARY_URL

If you would like, install _keras_

      $ sudo pip install keras

>In one instance,I had issues verifying keras installation 
      `from keras.models import Model` `Error: nomodule name h5py`

>`sudo pip install h5py` did not work. `sudo apt-get install python-h5py` helped. 


#Additional Installs 

I followed these steps to install OpenCV binaries for  Computer Vision related libraries

	$ cd $HOME
	$ mkdir opencv_src
	$ cd opencv_src/
	$ git clone https://github.com/Itseez/opencv.git
	$ cd opencv/
	$ mkdir release
	$ cd release/
	$ sudo apt install cmake
	$ cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local ..
	$ make
	$ sudo make install

Few other installations that were done

        $ sudo pip install Flask

Also installed mudicom for converting dicom to png

        $ apt-get install python-gdcm
        $ apt-get install dicom3tools
        $ pip install numpy Pillow mudicom


#References
* <https://www.digitalocean.com/community/tutorials/how-to-install-java-on-ubuntu-with-apt-get>
* <https://www.tensorflow.org/versions/r0.10/get_started/os_setup.html>
* <http://spark.apache.org/docs/latest/>
* <https://github.com/neurosnap/mudicom/blob/master/docs/install.rst>
