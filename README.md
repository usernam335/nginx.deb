# Как поднять окружение с кастомным nginx на VM

1. Cкачай каталог nginx-repo.
   Дерево каталога:







nginx-repo/



├── nginx-source


│   └── nginx-1.30.4.tar.gz


├── repo


│   ├── conf


│   └── pool


│       └── main


│           └── nginx


├── scripts


│   ├── bootstrap.sh


│   └── build-nginx.sh


└── Vagrantfile


2. Помести каталог в любое место

3. Подними VM:

<img width="1229" height="606" alt="Снимок экрана от 2026-08-16 11-54-45" src="https://github.com/user-attachments/assets/4d3ab832-bebc-4e3a-9bd9-36b1c8b44c9d" />


         cd nginx-repo/
______________________________________________________________
         vagrant up

5. Подключись к VM:

         vagrant ssh
   
6. Проверь работу nginx:

   <img width="1093" height="956" alt="Снимок экрана от 2026-08-16 11-56-29" src="https://github.com/user-attachments/assets/188b846f-6393-411f-b01b-a4869c77a843" />

         nginx -v
