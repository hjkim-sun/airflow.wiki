docker 설치가 불가능한 환경일 경우 db 와 redis를 별도 설치하여 Celery Executor 환경으로 실습 가능합니다. 


# 파이썬 가상환경 생성

$ sudo apt update  
$ sudo apt install python3.12  
$ sudo apt install python3.12-venv  
$ /usr/bin/python3.12 -m venv venv_airflow_3.12  
$ source venv_airflow_3.12/bin/activate  

# airflow 라이브러리 설치  
(airflow 버전은 최신 버전 확인하여 변경)
(venv_airflow_3.12) $ pip install "apache-airflow[celery]==2.9.2" --constraint "https://raw.githubusercontent.com/apache/airflow/constraints-2.9.2/constraints-3.12.txt"  

mysql backend DB를 사용하는 경우 mysql 관련 패키지도 함께 설치
(venv_airflow_3.12) $ pip install "apache-airflow[mysql]==2.9.2" --constraint "https://raw.githubusercontent.com/apache/airflow/constraints-2.9.2/constraints-3.12.txt"  

# OS 라이브러리 설치 
(venv_airflow_3.12) $ sudo apt install python3.12-dev pkg-config libmysqlclient-dev  

# mysql 설치&시작
(venv_airflow_3.12) $ sudo apt install mysql-server  
(venv_airflow_3.12) $ sudo service mysql-server start  

# Redis 설치
(venv_airflow_3.12) $ sudo apt install redis  
(venv_airflow_3.12) $ sudo service redis-server start  

