# Как поднять окружение с кастомным nginx на VM

1. Cкачай каталог nginx-repo.

    Дерево каталога:

<img width="453" height="317" alt="Снимок экрана от 2026-08-16 11-36-12" src="https://github.com/user-attachments/assets/178014cc-eaeb-41d1-8235-40b30fdec4cd" />


2. Помести каталог в любое место

3. Подними VM:

<img width="1229" height="606" alt="Снимок экрана от 2026-08-16 11-54-45" src="https://github.com/user-attachments/assets/4d3ab832-bebc-4e3a-9bd9-36b1c8b44c9d" />


         cd nginx-repo/
______________________________________________________________
         vagrant up

5. Подключись к VM:

         vagrant ssh
   
6. Проверь работу nginx:

<img width="1280" height="430" alt="Снимок экрана от 2026-08-16 12-06-43" src="https://github.com/user-attachments/assets/e2a6016e-0a7d-44f7-8cb4-ec7c416ed4b4" />

      sudo systemctl status nginx.service
