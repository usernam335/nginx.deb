# Как поднять окружение с кастомным nginx

1. Клонируй репозиторий.
2. Убедись, что в папке `repo/pool` лежит твой `.deb` пакет.
3. Сгенерируй индекс (если его нет):
   ```bash
     cd repo
  ______________________________________
     mkdir -p dists/main/binary-amd64
 _______________________________________ 
     sudo bash -c 'dpkg-scanpackages pool /dev/null | gzip -9c > dists/main/binary-amd64/Packages.gz'

4. Подними VM:
vagrant up
5. Зайди внутрь:
vagrant ssh
6.Проверь, что установлен твой пакет:

        dpkg -s nginx | grep -E "^(Package|Version|Source):"
_______________________________________________________________
        apt-cache policy nginx
