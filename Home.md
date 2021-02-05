Welcome to the ORACLE wiki!   
# 오라클 및 SQL Developer 설치 및 실행  

** ORACLE 사이트에서 19c 다운로드 설치 및 설정과정 **   

다운로드 받아서 압출풀기.  
관리자권한으로 setup.exe 실행  
cmd창 뜨면서 설치 마법사 실행됨.  
> 단일 인스턴스  
> 데스크톱 클래스  
> 가상계정사용  

기본설치:  
> C:드라이브 용량이 작지 않다면 C로가길 권장
> 디폴트 디렉토리 그대로 가길 권장
> 데이터베이스 버전:스탠다드 에디션 2로
> 디렉토리 백업해둘것

> 데이터베이스 파일위치: 
> 		전역데이터베이스 이름 변경하지 않음
> 		패스워드설정만 해줌 공부할때는 쉬운걸로
> 		컨테이너 해제  
> ** [19C 설치시 오라클 인스턴스 생성 및 시작중 54% 에서 멈추는 현상 참고 링크](https://amagrammer91.tistory.com/39) **  
> 		비밀번호 경고떠도 예

요약
> 설치 누름
> 제품설치 
> 	중간에 방화벽 엑세스 허용해줌
> 	설치가 잘 되고 있는지 세부정보 버튼눌러서 진행사항을 확인하면서 볼것  
> 	혹시 오류나면 윈도우 업데이트도 확인해볼것 다 하는 것이 좋음  

완료.  
		

에러메세지 안뜨면 기다려봐

//setup시 체크리스트 19c기준 경험상
1. setup.exe 우클릭 관리자권한실행
2. 패스워드 설정 밑에 컨테이너데이터베이스 생성 체크 해제
3. 54% 61% 정도에서 시간이 많이 걸림(고비) 에러메세지 안뜨면 일단은 취소하지 말것  
4. 파일 read/write 안된다는 에러는 용량부족  
5. 에러가 뜨는데도 계속버튼이 활성화되어있으면 계속을 눌러 진행 계속  
6. etc..
7. 한번에 설치가 제대로 안된경우 PC에 잔존하는 설치파일들을 깨끗이 제거해야 하는데 잘 안된다면  최후는 피씨 포맷..  
** [오라클 제거](https://gocoder.tistory.com/1129) **    
//
cmd 모드로 
//
1단계
sqlplus 명령어
사용자명 system
비밀번호      //커서 안움직임 비번 안보임 주의  
다음에 접속됨 뜨고  
SQL>  
뜨면 OK..  
//orcl 폴더 디렉토리 백업    
C:\Users\----\----\admin\orcl  
2단계  
//내가 관리할 파일 만들기  
//테이블 공간 만들기  
myts라는 이름의 테이블스페이스를 만든다.  
저장위치 지정  
용량설정  
SQL>CREATE TABLESPACE myts  
DATAFILE 'C:\Users\INHEE\Documents\admin\orcl\myts.dbf'  
SIZE 100M AUTOEXTEND ON NEXT 5M;  
3단계  
개인계정  
identified by 7700 >> 패스워드 설정  
default tablespace myts temporary tablespace temp;  
18 이후 버전  
ALTER SESSION SET "_ORACLE_SCRIPT"=true; //실행하고 c##붙이고 생성  
create user c##name identified by 비밀번호 default tablespace myts temporary tablespace temp;  
12 이전 버전(18포함)  
create user 이름 >> 계정 생성 //아이디 패스워드 잊으면 끝!!기억해야함  
4단계 관리자가 개인계정에 권한부여  
grant dba, connect, resource to 계정명;  
5단계  
exit로 빠져나왔다 개인계정으로 다시들어가보자  
사용자명 계정명  
비밀번호 비밀번호    
일반적으로  
C:\Users\INHEE>sqlplus 계정명/비밀번호  
로 한방에 로그인  
select user from dual;//생성된 계정 확인 명령어  
  
//
SQL Developer 모드로
//  
오라클사이트에서 검색에 SQL Developer 다운받아서 설치  
콘솔에서도 할수도 있고 developer에서 할수도 있다.  
계정은 콘솔에서 만들고나서  
//  
developer에서 초록색 더하기 버튼 Name 개인계정  
사용자 정보 비밀번호 입력후   
sid를 orcl로(설치할때 설정한 것으로)   
테스트 먼저해서 성공이 뜨면 접속  
//  
데이터에 대한 질문(명령) : 쿼리  
DB 잘한다 = 질문을 잘한다  
성능 = 속도  
SQL structure query language  
구조체->체계화된, 잘(good)  
질문을 잘 할수있는 언어  
SQL은 제어문이 없다  
PL/SQL(제어문 포함)  
  
테이블은 데이터 무결성이 반드시 지켜져야 한다. 보장  
과거 현재 미래 데이터 모두 스키마가 지켜져야 한다.  
//  
콘솔에서 작업하고 developer에서 확인 가능 ctrl+enter로는 확인 가능한데  
F5는 developer에코드가 commit까지 실행되면 다시 코드 내용으로 바뀜  
콘솔에서도 다시 원상태로 된것 확인   

ctrl +enter기능 체크  
select문 이어서 두줄 있을때
커서있는부분만 출력
select count(*) from tab01;
select count(sal) from tab01;