Welcome to the Logging wiki!

1、uwsgi启动命令
uwsgi --socket 127.0.0.1:3031 --http 103.79.77.166:5000 -w manage:app --chdir /data/flaskProject/ --wsgi-file flaskProject/manage.py --master --processes 4 --threads 2 --logto /data/mylog.log

2、关闭ubuntu进程
fuser -k 8000/tcp

3、下载依赖 
pip install -r requirements.txt
