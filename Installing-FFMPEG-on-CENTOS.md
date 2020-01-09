curl -LO https://johnvansickle.com/ffmpeg/builds/ffmpeg-git-amd64-static.tar.xz
tar xvf ffmpeg-git-amd64-static.tar.xz
cd ffmpeg-git-20*
sudo cp {ffmpeg,ffprobe} /usr/local/bin
sudo cp {ffmpeg,ffprobe} /bin
