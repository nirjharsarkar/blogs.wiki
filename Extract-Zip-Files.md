This command will extract zip files into a directory with name same as zip file name. 

    ls *.zip|awk -F'.zip' '{print "unzip -j -o "$0" -d "$1}'|sh

Did not want the folder structure inside the zip to be maintained, hence used the flag _-j_

I was using the data set from <http://www.osirix-viewer.com/datasets/> for image analysis and there was a need to junk the sub-folders (not the files) inside the zip files. 