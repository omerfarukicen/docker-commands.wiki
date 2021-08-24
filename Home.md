* docker-compose  -- Yükleme
* sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
* sudo chmod +x /usr/local/bin/docker-compose
* sudo docker-compose --verbose up -d
* sudo docker–compose --version
* docker-compose up -d 

* → docker-compose build: docker-compose.yml dosyasında yaratılan servisleri build eder. (docker-compose build <service_name>komutu ile belirlinen bir servisi build edebiliriz.)
* → docker-compose up: docker-compose.yml dosyasını çalıştırır ve servisleri ayağa kaldırır.
* → docker-compose logs: Bu komut ile Docker Compose loglarına erişebilirsiniz.
* → docker-compose down: Docker Compose’u tetiklediğimiz docker-compose.yml dosyasının bulunduğu path’e gidip bu komutu çalıştırırsak çalışan Container’ları sonlandırırız.