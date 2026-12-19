# MySQL Database Setup and Schema Implementation

## 1. Project Information

- Project: Employee Management Portal
- Database: MySQL
- MySQL Version: 8.4.13
- Database Name: employee_db
- Application Database User: employee_app
- Environment: Amazon Linux 2023 on AWS EC2
- Database Runtime: Docker container

## 2. Architecture

MySQL runs inside a Docker container named employee-mysql.

The database uses a Docker named volume called employee-mysql-data
to persist database files independently of the container lifecycle.

The MySQL port is mapped to 127.0.0.1:3306 on the EC2 host.
It is not exposed on the EC2 network interface.

## 3. Create MySQL Docker Container

### Step 1: Enter the project directory

    cd ~/devops-projects/employee-management-devops

### Step 2: Enter the MySQL root password securely

    read -s -p "Enter MySQL root password: " MYSQL_ROOT_PASSWORD
    echo

### Step 3: Start the MySQL container

    docker run -d \
      --name employee-mysql \
      -e MYSQL_ROOT_PASSWORD="$MYSQL_ROOT_PASSWORD" \
      -e MYSQL_DATABASE=employee_db \
      -p 127.0.0.1:3306:3306 \
      -v employee-mysql-data:/var/lib/mysql \
      mysql:8.4

### Step 4: Remove the password from the shell variable

    unset MYSQL_ROOT_PASSWORD

### Step 5: Verify the container

    docker ps -a --filter name=employee-mysql

### Step 6: Check MySQL container logs

    docker logs employee-mysql

Note: The container may take some time to initialize MySQL.

## 4. Verify MySQL Database

Connect to MySQL inside the Docker container:

    docker exec -it employee-mysql mysql -uroot -p

Enter the root password when prompted.

Execute:

    SHOW DATABASES;
    SELECT VERSION();

Expected database:

    employee_db

Expected MySQL version:

    8.4.13

Exit:

    exit

## 5. Create a Dedicated Application Database User

The Flask application must not connect using the MySQL root account.

Connect as root:

    docker exec -it employee-mysql mysql -uroot -p

Create a dedicated application user with a randomly generated password:

    CREATE USER 'employee_app'@'%' IDENTIFIED BY RANDOM PASSWORD;

Save the generated password securely. Never commit it to GitHub.

Grant only the required application permissions:

    GRANT SELECT, INSERT, UPDATE, DELETE
    ON employee_db.*
    TO 'employee_app'@'%';

Verify permissions:

    SHOW GRANTS FOR 'employee_app'@'%';

Exit:

    exit

Expected permissions:

- SELECT
- INSERT
- UPDATE
- DELETE

The application account does not receive CREATE, ALTER or DROP privileges.

## 6. Python Database Dependencies

Activate the Python virtual environment:

    cd ~/devops-projects/employee-management-devops
    source venv/bin/activate

Install database dependencies:

    pip install PyMySQL python-dotenv

Record installed dependencies:

    pip freeze > requirements.txt

Verify:

    cat requirements.txt

Packages added:

- PyMySQL 1.2.4
- python-dotenv 1.2.1

## 7. Configure Database Environment Variables

Create a local .env file.

The file must not be committed to GitHub.

Enter the application database password securely:

    read -s -p "Enter employee_app MySQL password: " DB_PASSWORD
    echo

Create the configuration:

    printf 'DB_HOST=127.0.0.1\nDB_PORT=3306\nDB_NAME=employee_db\nDB_USER=employee_app\nDB_PASSWORD=%s\n' "$DB_PASSWORD" > .env

Restrict file permissions:

    chmod 600 .env

Clear the shell variable:

    unset DB_PASSWORD

The .env file contains:

    DB_HOST=127.0.0.1
    DB_PORT=3306
    DB_NAME=employee_db
    DB_USER=employee_app
    DB_PASSWORD=<your-secret-password>

Never replace the placeholder with an actual password in this documentation.

## 8. Verify Environment Configuration

Run:

    python -c "from dotenv import load_dotenv; import os; load_dotenv(); keys=['DB_HOST','DB_PORT','DB_NAME','DB_USER','DB_PASSWORD']; missing=[k for k in keys if not os.getenv(k)]; print('Missing variables:', missing if missing else 'None'); print('Database configuration:', 'PASS' if not missing else 'FAIL')"

Expected output:

    Missing variables: None
    Database configuration: PASS

## 9. Test Python-to-MySQL Connectivity

Run:

    python -c "from dotenv import load_dotenv; import os, pymysql; load_dotenv(); conn=pymysql.connect(host=os.getenv('DB_HOST'), port=int(os.getenv('DB_PORT')), user=os.getenv('DB_USER'), password=os.getenv('DB_PASSWORD'), database=os.getenv('DB_NAME')); cur=conn.cursor(); cur.execute('SELECT DATABASE(), VERSION(), CURRENT_USER()'); print('Database connection successful'); print(cur.fetchone()); cur.close(); conn.close()"

Expected output:

    Database connection successful
    ('employee_db', '8.4.13', 'employee_app@%')

## 10. Create the Database Schema

Create the database directory:

    mkdir -p database

Create the schema file:

    database/schema.sql

The SQL file creates the employees table.

Table columns:

| Column | Data type | Description |
|---|---|---|
| id | INT | Auto-increment primary key |
| employee_code | VARCHAR(20) | Unique employee code |
| first_name | VARCHAR(100) | Employee first name |
| last_name | VARCHAR(100) | Employee last name |
| email | VARCHAR(150) | Unique email address |
| phone | VARCHAR(20) | Contact number |
| department | VARCHAR(100) | Department |
| designation | VARCHAR(100) | Job designation |
| salary | DECIMAL(10,2) | Employee salary |
| date_of_joining | DATE | Joining date |
| created_at | TIMESTAMP | Record creation time |
| updated_at | TIMESTAMP | Automatically updated timestamp |

The complete SQL definition is maintained in:

    database/schema.sql

## 11. Execute the Database Schema

The application user does not have CREATE permission.

Therefore, execute database schema changes using the MySQL administrator account.

First, enter the root password securely:

    read -s -p "Enter MySQL root password: " MYSQL_ROOT_PASSWORD
    echo

Execute the schema through the MySQL client inside Docker:

    docker exec -i -e MYSQL_PWD="$MYSQL_ROOT_PASSWORD" employee-mysql mysql -uroot employee_db < database/schema.sql

Capture the execution result:

    RESULT=$?

Clear the password:

    unset MYSQL_ROOT_PASSWORD

Check the result:

    if [ "$RESULT" -eq 0 ]; then
        echo "Employee table created successfully"
    else
        echo "Schema execution failed"
    fi

Expected output:

    Employee table created successfully

## 12. Verify the Database Table

Use the application database account to verify the table.

    python -c "from dotenv import load_dotenv; import os, pymysql; load_dotenv(); conn=pymysql.connect(host=os.getenv('DB_HOST'), port=int(os.getenv('DB_PORT')), user=os.getenv('DB_USER'), password=os.getenv('DB_PASSWORD'), database=os.getenv('DB_NAME')); cur=conn.cursor(); cur.execute('SHOW TABLES'); print('Tables:', cur.fetchall()); cur.execute('DESCRIBE employees'); print('\nEmployee table structure:'); [print(row) for row in cur.fetchall()]; cur.close(); conn.close()"

Verified output:

    Tables: (('employees',),)

The DESCRIBE command confirmed all 12 columns and their definitions.

## 13. Troubleshooting and Lessons Learned

### Issue 1: MySQL command not found

Error:

    bash: mysql: command not found

Cause:

The MySQL server runs inside Docker. The MySQL command-line client was not installed on the EC2 host.

Resolution:

Use the MySQL client inside the container:

    docker exec -i employee-mysql mysql -uroot -p employee_db < database/schema.sql

For non-interactive password input, use the secure password-variable procedure documented in Section 11.

### Issue 2: CREATE command denied

Error:

    pymysql.err.OperationalError:
    (1142, "CREATE command denied to user 'employee_app'...")

Cause:

The application database user has only SELECT, INSERT, UPDATE and DELETE permissions.

Resolution:

Keep application permissions restricted. Execute schema changes using the MySQL root administrator.

### Issue 3: Bash history expansion error

Error:

    bash: !': event not found

Cause:

Bash interpreted the exclamation mark in a Python command string as history expansion.

Resolution:

Disable interactive history expansion for the current shell:

    set +H

Alternatively, avoid exclamation marks in command strings.

### Issue 4: Database configuration verification

Use the Python dotenv verification command in Section 8.

Do not display or share the contents of .env.

## 14. Security Practices

- Never use MySQL root credentials in Flask application code.
- Use a dedicated application database account.
- Grant only the permissions required by the application.
- Keep .env out of GitHub.
- Restrict .env permissions using chmod 600.
- Never commit passwords, tokens or AWS credentials.
- Never commit MySQL data files or database passwords.
- Execute database schema changes using an administrator account.

## 15. Database Persistence and Sandbox Recovery

The Docker volume employee-mysql-data stores MySQL data outside the container filesystem.

Check the volume:

    docker volume inspect employee-mysql-data

Important:

A Docker volume on a temporary EC2 instance does not survive deletion of that instance.

Before sandbox expiry, database backups must be exported and stored somewhere persistent if the actual employee records need to be retained.

For a fresh EC2 instance, recreate Docker, the MySQL container, database, application user and schema using this documentation.

## 16. Implementation Status

- [x] MySQL Docker container created.
- [x] Persistent Docker volume configured.
- [x] employee_db database created.
- [x] employee_app user created.
- [x] Restricted database permissions verified.
- [x] PyMySQL installed.
- [x] python-dotenv installed.
- [x] requirements.txt updated.
- [x] .env configuration created.
- [x] Python-to-MySQL connectivity verified.
- [x] database/schema.sql created.
- [x] Employees table created.
- [x] Table structure verified.
- [ ] Documentation committed and pushed to GitHub.
