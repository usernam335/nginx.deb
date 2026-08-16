# Как поднять окружение с кастомным nginx на VM

1. Cкачай репозиторий nginx-repo.



2. 
4. Сгенерируй индекс (если его нет):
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
