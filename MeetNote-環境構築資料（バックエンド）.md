# MeetNote 環境構築資料（バックエンド）

## 必要なツールとバージョン

1. **JDK**
   - バージョン: OpenJDK 17
   - ダウンロードリンク: [[OpenJDK公式サイト](https://openjdk.org/)](https://openjdk.org/)

2. **Eclipse IDE**
   - バージョン: Eclipse IDE for Enterprise Java and Web Developers 2023-09
   - ダウンロードリンク: [[Eclipse公式サイト](https://www.eclipse.org/downloads/)](https://www.eclipse.org/downloads/)

3. **Spring Boot**
   - バージョン: 2.7.5
   - 利用方法: Spring Initializrを使用してプロジェクトを生成。

4. **Maven**
   - バージョン: 3.8.6
   - ダウンロードリンク: [[Maven公式サイト](https://maven.apache.org/download.cgi)](https://maven.apache.org/download.cgi)

---

## 環境構築手順

### 1. JDKのインストール
1. OpenJDKをダウンロードし、システムにインストールします。
2. 環境変数`JAVA_HOME`にJDKのインストールパスを設定。
3. コマンドラインで以下を実行し、バージョンを確認:
   ```bash
   java -version
   ```

### 2. Eclipseのインストール
1. Eclipse IDEをダウンロードし、解凍します。
2. `eclipse.exe`を実行し、ワークスペースを設定。

### 3. Spring Bootプロジェクトの作成
1. [[Spring Initializr](https://start.spring.io/)](https://start.spring.io/)にアクセス。
2. 以下の設定でプロジェクトを生成:
   - **Project**: Maven
   - **Language**: Java
   - **Spring Boot**: 2.7.5
   - **Dependencies**: Spring Web, Spring Data JPA, H2 Database
3. ダウンロードしたプロジェクトをEclipseにインポート:
   - 「File」 > 「Import」 > 「Existing Maven Projects」を選択。

### 4. Mavenの設定
1. Mavenをインストールし、環境変数`MAVEN_HOME`にインストールパスを設定。
2. コマンドラインで以下を実行し、バージョンを確認:
   ```bash
   mvn -version
   ```

### 5. プロジェクトのビルドと実行
1. Eclipseでプロジェクトを右クリックし、「Run As」 > 「Spring Boot App」を選択。
2. コンソールに「Started Application」が表示されれば起動成功。

---

## 確認用エンドポイント

### 全議事録取得
- **URL**: `http://localhost:8081/minutes`
- **HTTPメソッド**: GET

### 議事録詳細取得
- **URL**: `http://localhost:8081/minutes/{id}`
- **HTTPメソッド**: GET

### 新規議事録作成
- **URL**: `http://localhost:8081/minutes`
- **HTTPメソッド**: POST

### 議事録更新
- **URL**: `http://localhost:8081/minutes/{id}`
- **HTTPメソッド**: PUT

### 議事録削除
- **URL**: `http://localhost:8081/minutes/{id}`
- **HTTPメソッド**: DELETE

---

## 注意事項
- **ポート番号**: デフォルトで8081を使用。変更が必要な場合は`application.properties`で設定可能。
- **H2データベース**: 開発中はH2を使用。プロダクション環境では他のRDBMSに切り替えることを推奨。