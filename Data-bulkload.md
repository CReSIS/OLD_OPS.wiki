# Data bulkload
If you would like to load a portion of the database when creating a new build, use the following procedure:

### Select the desired data
* Use [OPS](http://ops.cresis.ku.edu/) to digitize a polygon over the desired area and get the WTK coordinates.  
* In MATLAB, type `edit opsGetFramesWithinPolygon.m`
* Append the script with the following code (gathers just the unique segments):

`for idx=1:length(decodedJson.frame)`   
`seg{idx} = decodedJson.frame{idx}(1:11);`   
`end`  
`unique(seg)`   


* After collecting the desired segments with the above script, run opsGetInitialData to produce a URL that you will use to download the datapack
* Import and boot the template VM
* Download the datapacks from the URLs generated from opsGetInitialData
* Open a terminal and enter the following code:

`sudo -i`   
`yum update -y`   
`mkdir -p /vagrant && cd /vagrant`   
`git clone https://github.com/cresis/OPS.git .`    
`mv /home/ops/Downloads/*.tar.gz /vagrant/data/postgresql/`  
`vi /vagrant/conf/provisions.sh`   
`i`   
Set installPgData = 1 (near the top of the file, under 'SET SOME STATIC INPUTS'), then press Esc   
`:x`   
`reboot`   

At this point, you can continue to follow the instructions [here](https://github.com/CReSIS/OPS/wiki/Virtual-Machine-Builds).  Note that this may take significantly longer to build, depending on how much data is being loaded.  A sample datapack has already been created which contains a few frames from each of the radar systems at both the Arctic and Antarctic (current as of 1/1/2016), and can be optionally loaded in at the beginning of the provisions script.