# 동의대학교 조기취업과 1팀 동계학기 프로젝트
## 역할
### 계획 및 시나리오
- 김재혁(@marlborovista) 신희연(@topaz-log)
### 프론트엔드 개발
- 황진헌(@Ground-you) 김려원(@onyu0274i)
### 백엔드 개발
- 황진현(@layram15) 박민제(@rlacnl)
## 기술 스택

- PHP 8.3
- Laravel 13
- Vue 3
- Inertia
- Vite
- Tailwind CSS
- MySQL
- Apache

## 미리 설치할 것

- PHP, Composer, Node.js
- MySQL
- DB Tools

## 처음 설정하기

1. 저장소를 받습니다.

```bash
git clone https://github.com/Ground-you/deuWinterPJ.git
cd deuWinterPJ
git checkout develop
```

2. PHP 패키지를 설치합니다.

```bash
composer install
```

3. 프론트엔드 패키지를 설치합니다.

```bash
npm install
```

4. 환경설정 파일을 만듭니다.

```bash
copy .env.example .env
```

5. `.env`를 열고 아래 값을 직접 넣습니다.

- `APP_URL`: 브라우저에서 열 주소. 예: `http://127.0.0.1:8000`
- `DB_CONNECTION=mysql`
- `DB_HOST=127.0.0.1`
- `DB_PORT=3306`
- `DB_DATABASE`: DBeaver에서 만든 DB 이름
- `DB_USERNAME`: MySQL 사용자
- `DB_PASSWORD`: MySQL 비밀번호

`.env`는 비밀번호가 들어가므로 Git에 올리지 않습니다.

6. 앱 키를 만듭니다.

```bash
php artisan key:generate
```

7. MySQL에 접속한 뒤 데이터베이스를 만듭니다. 이름은 `.env`의 `DB_DATABASE`와 같아야 합니다.

8. 테이블을 만듭니다.

```bash
php artisan migrate
```

9. 라라벨 서버를 실행합니다.

```bash
php artisan serve
```

10. 프론트엔드 개발 서버를 실행합니다.

```bash
npm run dev
```

11. 브라우저에서 `.env`에 적은 `APP_URL`을 엽니다.

## 코딩 스타일

- Vue 변수와 함수: camelCase. 예: `isModalOpen`, `closePopup`
- PHP 메서드: camelCase. 예: `returnToLobby`, `checkoutItems`
- PHP 클래스 파일과 Vue 컴포넌트 파일: PascalCase. 예: `HomeController.php`, `ProductCard.vue`

## 브랜치

- `main`: 배포하기 전엔 올리지 않음
- `develop`: 환경설정과 합친 작업을 올려야함
- `feature/기능명`: 기능 작업 후 `develop`에 합쳐야함

작업 순서:

1. `develop`을 pull 합니다
2. `feature/기능명` 브랜치를 만듭니다
3. 의미 있는 단위로 커밋합니다
4. `develop`을 기능 브랜치에 merge하고 충돌을 해결합니다
5. 기능 브랜치를 `develop`에 합칩니다

## 자주 막히는 부분

- `composer install` 또는 `npm install`을 하지 않으면 실행되지 않음
- `.env`의 DB 이름, 사용자, 비밀번호가 DB Tools 접속 정보와 다르면 연결되지 않음
- `php artisan migrate`를 하지 않으면 테이블이 없어 실행 중 오류가 날 수 있기때문에 항상 pull하고 실행한번 해보는걸 권장
- migrate 전에 `.env`의 DB 정보가 맞는지, MySQL이 켜져 있는지, 데이터베이스가 만들어져 있는지 확인
- 이미 만든 테이블을 다시 만들 필요는 없고, 오류가 나면 migrate를 다시 실행

