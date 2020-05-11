# 주제
## Vending Machine
소비자 모드로 상품의 구입이 가능하고 관리자 모드로 상품의 관리가 가능한 자판기 프로그램

# 역할 분담
## 박천성
* 상품리스트 확인, 상품수정, 상품삭제, 상품추가, 상품검색, 상품구입(공동제작) 함수 담당   

## 장아린 
* 동전 수량 확인, 동전 리필, 데이터 저장 및 불러오기, 관리자용 비밀번호 변경, 상품구입(공동제작), main 함수 담당


***

# 1. 프로그램 설명

처음 프로그램이 시작되면 product.txt파일에 저장된 내용을 불러온다.   
소비자 모드의 선택 메뉴들이 출력되고 후에 관리자 모드를 선택하면 관리자 모드의 메뉴가 출력된다.

## 1) 헤더파일 종류
* crud.h 헤더파일   
CRUD 기능을 하는 함수들과 fileIO 함수, 검색함수, 상품선택함수를 포함한 헤더파일   

* vendingMachine.h 헤더파일   
소비자모드 메뉴 출력함수, 관리자모드 메뉴 출력함수, 동전리필 함수, 비밀번호 변경 함수를 포함한 헤더파일

## 2) 함수 종류
* int addProduct(Product *p);
* void readProduct(Product p);
* void loopRead(Product *p[], int curi);
* void updateProduct(Product *p[],int curi);
* void deleteProduct(Product *p[],int curi);
* int selectNum(Product *p[], int curi);
* int loadData(Product *p[]);
* void saveData(Product *p[],int count);
* void searchName(Product *s[], int curi);
* void buyProduct(Product *p[], Coin *coin, int curi);
* int listConsumer();
* int listAdministrator();
* int coinRefill(Coin *coin);
* int changePassword(char* password);


## 3) 프로젝트에서 사용한 구조체
* **Product 구조체**  
이름, 무게, 가격, 수량을 저장하는 구조체이다. main.c함수에서는 포인터 배열로 선언하였다.   

* **bool 자료형**   
숫자 1을 true, 숫자 0을 false   

* **Coin 구조체**   
백원의 수량, 오백원의 수량, 자판기 안의 총 동전들의 값

## 4) main함수에서 쓰이는 중요한 변수
* **int count, int curi**    
count는 현재 데이터에 존재하는 Product 개수를 의미하고curi는 Product 배열 맨끝을 가리키는 변수이다.   
데이터를 삭제하게 될 경우count가 줄어들더라도curi를 사용해서 배열을 끝까지 읽을 수 있다.   

* **char password[5]**   
administrator 모드로 들어갈 때 필요한 비밀번호.
int check 가 0이면 비밀번호를 설정해 주고 check 값이 1로 바뀐다.   
그 다음 부터는 설정한 비밀번호와 입력받은 비밀번호가 다를 경우 관리자 모드에 들어갈 수 없다.   

* **bool consumer**   
consumer이 true 인지 false인지에 따라 소비자 모드나 관리자 모드에 해당하는 반복문이 실행된다.   

* **bool exit**   
exit이 true값을 가질 경우 반복문을 빠져나가게 되고 프로그램은 종료된다.

***

## <소비자모드>
1. **상품 리스트 확인**   
loopRead 를 이용하여 반복문을 통해 전체 상품과 상품의 정보를 출력한다.   

1. **상품 구입**   
buyProduct 을 통해 구입할 상품과 수량을 고르고 사용자가 적절한 금액을 입력하면 상품과 잔돈을 출력해주고, coin.baekwon과 coin.o_baekwon의 값을 수정한다. 상품이 부족하거나 잔돈이 부족할 경우 return을 통해 함수 밖으로 빠져나온다.   

1. **관리자 모드로 변환**   
사용자의 입력이 저장된 비밀번호와 일치하면 관리자 모드 메뉴를 출력한다.   
프로그램 실행 후 처음으로 진입 시에는 사용자로부터 새로운 비밀번호를 입력받아 비밀번호를 초기화한다. 

1. **종료**   
프로그램을 종료한다.

## <관리자 모드>
1. **상품 리스트 확인**   
loopRead 함수를 이용하여 반복문을 통해 전체 상품과 상품의 정보를 출력한다.   

1. **상품 정보 수정**   
updateProduct 함수를 사용하여 선택된 상품의 정보를 변경한다.
1. **상품 삭제**   
삭제하고 싶은 상품의 인덱스를 입력 받고 free() 함수를 이용하여 해당 상품의 메모리를 해제 해준다.   

1. **상품 추가**   
malloc 함수를 이용하여 메모리를 할당해 준 다음 addProduct 함수를 통해 이름, 수량, 무게, 가격을 저장해준다.   

1. **상품 검색**   
사용자가 입력한 단어가 들어가는 모든 상품과 해당 상품들의 정보를 출력한다.

1. **비밀번호 변경**   
바꾸고 싶은 비밀번호를 두 번 입력 받고 똑같이 두 번 입력했을 경우 그 비밀번호로 바꿔준다.   

1. **동전 수량 확인**   
현재 자판기에 남아있는 동전의 수량을 확인한다.   

1. **동전 리필**   
coinRefill 함수를 실행하여 리필 받을 동전 수량을 입력 받은 만큼 추가해준다.   

1. **소비자 모드로 변환**   
소비자 모드 메뉴를 출력한다.   

1. **저장하기**   
상품 데이터를 product.txt 파일에 저장한다  . 

1. **종료**   
프로그램을 종료한다.