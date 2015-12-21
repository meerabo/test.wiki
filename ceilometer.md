# Building Python Ceilometer Client 1.5.1

The following build instructions have been tested with Ceilometer Client 1.5.1 on RHEL 7 & 6 and SLES 12 & 11 for IBM Linux on z Systems.

**General Notes:**

i) When following the steps below please use a standard permission user unless otherwise specified.

ii) A directory `<source_root>` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it

# Building Ceilometer Client

1. Install the build system dependencies

 For RHEL 6.6 & RHEL 7.1

		yum install -y git \
		               python-devel \
		               python-setuptools \
		               python-setuptools-devel \
		               python-virtualenv \
		               findutils \
		               gcc \
					   wget
 For SLES 11 & SLES 12

		zypper install -y git-core \ 
		                  wget \
		                  gcc \
		                  python-devel \
		                  zlib-devel

2. Create the source_root

        mkdir -p <source_root>
		cd /<source_root>/
		   
3. Install Python 2.7.8 as a dependency (For RHEL 6 & SLES 11 Only) 

   3.1. Issue the following commands to obtain pre-built dependencies:	
	
	    RHEL 6:
		
		yum install -y make gcc-c++ tar ncurses-devel patch zlib-devel bzip2-devel xz openssl-devel curl
		
		SLES 11:

		zypper install -y make gcc-c++ tar ncurses-devel patch zlib-devel libbz2-devel xz openssl-devel curl 
		
   3.2. Download the Python source code:
	
		cd /<source_root>/
		wget https://www.python.org/ftp/python/2.7.8/Python-2.7.8.tar.xz
		tar -xf Python-2.7.8.tar.xz
		
   3.3. Configure:
	
		cd /<source_root>/Python-2.7.8
		./configure --prefix=/usr/local --exec-prefix=/usr/local
	
   3.4. Make and Install :
    	
		make
		make install


		
4. Install python modules dependencies

   4.1. Install pip 
	
		RHEL 6: 
		
		curl -o /tmp/ez_setup.py https://bootstrap.pypa.io/ez_setup.py
		/usr/local/bin/python2.7 /tmp/ez_setup.py
		/usr/local/bin/easy_install pip
                
        RHEL 7:
		
		easy_install pip

		SLES 11:
		
		curl -o /tmp/ez_setup.py https://bootstrap.pypa.io/ez_setup.py
		/usr/local/bin/python2.7 /tmp/ez_setup.py
		/usr/local/bin/easy_install pip==1.2.1
		
		SLES 12:
		Remove existing easy_install file and Reinstall 

		rm -f ez_setup.py*
		wget https://bootstrap.pypa.io/ez_setup.py && python ez_setup.py	   
		easy_install pip==1.2.1

		

   4.2. Now use pip to install other dependencies
		  
		pip install pbr
		pip install virtualenv
	   
		SLES 11 & SLES 12 :

		pip install funcsigs

5. Download the version 1.5.1 of Ceilometer

		cd /<source_root>/
        git clone https://github.com/openstack/python-ceilometerclient.git
		cd python-ceilometerclient
        git checkout 1.5.1
		  

		  
6. Install Ceilometer's python requirements


	Change the oslo.utils version to be compatible for testcases
 
		sed -i '/oslo.utils>=1.2.0/c\oslo.utils==1.3.0' requirements.txt
		   
		pip install -r requirements.txt

7. Add the missing modules required for running test cases (For RHEL 7 & SLES 12 Only)
 
		mkdir -p <PATH-TO-PYTHON-PACKAGE>/site-packages/oslo/serialization	
		cp <PATH-TO-PYTHON-PACKAGE>/site-packages/oslo_serialization/__init__.py  <PATH-TO-PYTHON-PACKAGE>/site-packages/oslo/serialization/	
		cp <PATH-TO-PYTHON-PACKAGE>/site-packages/oslo_serialization/jsonutils.py  <PATH-TO-PYTHON-PACKAGE>/site-packages/oslo/serialization/
		
	**NOTE :** Replace `<PATH-TO-PYTHON-PACKAGE>` with /usr/lib/python2.7

8. (Optional) Install test requirements and test

		SLES11 :
		
		pip install linecache2
		pip install unittest2

	**NOTE:** pip 1.2.1 install on SLES 11 sometimes has issues - if one of these fails to install, simply run the install a second time and it will complete
		
		pip install -r test-requirements.txt
		./run_tests.sh -N
		
	**NOTE:** SLES 12 reports a syntax error whilst installing unittest2. However, the Client successfully installs and passes all 192 tests


9. Install and Verify
    
		python setup.py install
		ceilometer --help
   
		   
### References:
https://github.com/openstack/python-ceilometerclient/		   
