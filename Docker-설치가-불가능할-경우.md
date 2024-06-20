docker 설치가 불가능한 환경일 경우 db 와 redis를 별도 설치하여 Celery Executor 환경으로 실습 가능합니다. 


# OS Level 준비
### 파이썬 가상환경 생성

$ sudo apt update  
$ sudo apt install python3.12  
$ sudo apt install python3.12-venv  
$ /usr/bin/python3.12 -m venv venv_airflow_3.12  
$ source venv_airflow_3.12/bin/activate  

### airflow 라이브러리 설치  
(airflow 버전은 최신 버전 확인하여 변경)
(venv_airflow_3.12) $ pip install "apache-airflow[celery]==2.9.2" --constraint "https://raw.githubusercontent.com/apache/airflow/constraints-2.9.2/constraints-3.12.txt"  

mysql backend DB를 사용하는 경우 mysql 관련 패키지도 함께 설치
(venv_airflow_3.12) $ pip install "apache-airflow[mysql]==2.9.2" --constraint "https://raw.githubusercontent.com/apache/airflow/constraints-2.9.2/constraints-3.12.txt"  

### OS 라이브러리 설치 
(venv_airflow_3.12) $ sudo apt install python3.12-dev pkg-config libmysqlclient-dev  

### mysql 설치&시작
(venv_airflow_3.12) $ sudo apt install mysql-server  
(venv_airflow_3.12) $ sudo service mysql-server start  

### Redis 설치
(venv_airflow_3.12) $ sudo apt install redis  
(venv_airflow_3.12) $ sudo service redis-server start  
<br/>
<br/>
<br/>


# airflow 셋업
(venv_airflow_3.12) $ airflow db init  
(위 명령 수행시 $HOME/airflow 디렉토리가 생성됨)  
<br/>
<br/>
(venv_airflow_3.12) $ vi airflow/airflow.cfg
<br/>
아래 두 파라미터 수정 
result_backend = db+mysql://airflow:airflow@127.0.0.1:3306/airflow
sql_alchemy_conn = mysql+mysqldb://airflow:airflow@127.0.0.1:3306/airflow
<br/>
<br/>

(venv_airflow_3.12) $ airflow db init  
(mysql DB에 스키마 및 테이블 셋팅)

