### conda install
	wget https://repo.anaconda.com/archive/Anaconda2-2018.12-Linux-x86_64.sh
	bash Anaconda2-2018.12-Linux-x86_64.sh 
	sudo vi /etc/profile
	export PATH=/home/starjjbang/anaconda2/bin:$PATH
	
### pysam install
	conda config --set ssl_verify False
	conda install -c R pysam