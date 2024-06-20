docker 설치가 불가능한 환경일 경우 db 와 redis를 별도 설치하여 Celery Executor 환경으로 실습 가능합니다. 


# OS Ready
### 파이썬 가상환경 생성

$ sudo apt update  
$ sudo apt install python3.12  
$ sudo apt install python3.12-venv  
$ /usr/bin/python3.12 -m venv venv_airflow_3.12  
$ source venv_airflow_3.12/bin/activate  

### airflow 라이브러리 설치  
(airflow 버전은 최신 버전 확인하여 변경)  
(venv_airflow_3.12) $ pip install "apache-airflow[celery]==2.9.2" --constraint "https://raw.githubusercontent.com/apache/airflow/constraints-2.9.2/constraints-3.12.txt"  

### OS 라이브러리 설치 
(venv_airflow_3.12) $ sudo apt install python3.12-dev pkg-config libmysqlclient-dev build-essential  

(mysql backend DB를 사용하는 경우 mysql 관련 패키지도 함께 설치)  
(venv_airflow_3.12) $ pip install "apache-airflow[mysql]==2.9.2" --constraint "https://raw.githubusercontent.com/apache/airflow/constraints-2.9.2/constraints-3.12.txt"  
<br/>
( example_kubernetes_executor dag load용 설치)  
(venv_airflow_3.12) $ pip install "apache-airflow[cncf.kubernetes]==2.9.2" --constraint "https://raw.githubusercontent.com/apache/airflow/constraints-2.9.2/constraints-3.12.txt"  
<br/>
### mysql 설치&시작
(venv_airflow_3.12) $ sudo apt install mysql-server  
(venv_airflow_3.12) $ sudo service mysql start  

### Redis 설치
(venv_airflow_3.12) $ sudo apt install redis  
(venv_airflow_3.12) $ sudo service redis-server start  
<br/>
<br/>
# airflow DB Setup  
### default setup  
(venv_airflow_3.12) $ airflow db init  
(위 명령 수행시 $HOME/airflow 디렉토리가 생성됨)  
<br/>
<br/>
### 파라미터 수정  
(venv_airflow_3.12) $ cd airflow  
(venv_airflow_3.12)~airflow$ vi airflow.cfg
<br/>
(아래 파라미터 찾아 수정)  
executor = CeleryExecutor  
sql_alchemy_conn = mysql+mysqldb://airflow:airflow@127.0.0.1:3306/airflow_db  
result_backend = db+mysql://airflow:airflow@127.0.0.1:3306/airflow_db  
broker_url = redis://127.0.0.1:6379/0
<br/>
<br/>
### DB 스키마 셋업  
(venv_airflow_3.12)~airflow$ sudo /usr/bin/mysql -u root -p  
(Enter 입력)  
mysql> CREATE DATABASE airflow_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;  
mysql> CREATE USER 'airflow' IDENTIFIED BY 'airflow';  
mysql> GRANT ALL PRIVILEGES ON airflow_db.* TO 'airflow';   
<br/>
(venv_airflow_3.12)~airflow$ airflow db init  
(mysql의 airflow_db 내 테이블 셋팅됨)  
<br/>
### 기본 SQLite 삭제 
(venv_airflow_3.12)~airflow$ rm airflow.db  
<br/>
### 디렉토리 생성  
(venv_airflow_3.12)~airflow$ mkdir dags plugins config  
<br/>
### airflow Create web User
(venv_airflow_3.12) $ airflow users create \  
                             --username airflow \  
                             --firstname admin \  
                             --lastname admin \  
                             --role Admin \  
                             --email myemail@email.com \  
                             --password airflow   
<br/>
# airflow start 
(venv_airflow_3.12) $ airflow webserver  
(venv_airflow_3.12) $ airflow scheduler  
(venv_airflow_3.12) $ airflow celery worker  
<br/>
웹 브라우저를 열고 localhost:8080 접속 및 example dag 수행하여 정상 처리되는지 확인  
프로세스를 백그라운드로 실행할 경우 -D 옵션 추가  
<br/>
(venv_airflow_3.12) $ airflow webserver -D  
(venv_airflow_3.12) $ airflow scheduler -D  
(venv_airflow_3.12) $ airflow celery worker -D  
<br/>
