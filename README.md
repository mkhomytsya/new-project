
# new-project

## Інструкція зі створення нового репозиторію та гілки розробки

1. Створіть новий каталог для проекту:
    ```
    mkdir new-project
    cd new-project
    ```

2. Ініціалізуйте новий публічний Git-репозиторій:
    ```
    git init
    ```

3. Створіть файл README.md з початковим текстом:
    ```
    echo "# new-project" > README.md
    ```

4. Додайте файл до індексу та зробіть перший коміт:
    ```
    git add README.md
    git commit -m "init"
    ```

5. Створіть новий репозиторій на GitHub та підключіть локальний репозиторій:
    ```
    git remote add origin git@github.com:<your-username>/new-project.git
    git branch -M main
    git push -u origin main
    ```

6. Створіть нову гілку development і перейдіть до неї:
    ```
    git checkout -b development
    ```

7. Додайте інструкцію до README.md.

8. Додайте зміни до індексу та зробіть Smart Commit:
    ```
    git add README.md
    git commit -m "PROM-42164 #done #comment Додано інструкцію для розробників"
    git push -u origin development
    ```

9. Об'єднайте зміни з гілки development у main:
    ```
    git checkout main
    git merge development
    git push origin main
    ```

10. Перевірте статус:
    ```
    git status
    ```

