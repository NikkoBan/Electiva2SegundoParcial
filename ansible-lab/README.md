# Practica: Laboratorio Ansible con Docker

## Objetivo
Administrar dos contenedores Ubuntu con Ansible para consultar su hostname y sistema operativo, crear `/tmp/ansible-demo/info.txt` y generar los directorios `logs`, `backup` y `config` mediante un loop.

## Requisitos
- Docker Engine y Docker Compose.
- Python 3 en el equipo de control.
- Ansible, la coleccion `community.docker` y el paquete Python `docker`.

Instala las dependencias de Ansible en el equipo de control:

```bash
python3 -m pip install ansible docker
ansible-galaxy collection install community.docker
```

## Iniciar los contenedores
Desde esta carpeta (`ansible-lab`), ejecuta:

```bash
docker compose up -d
docker ps
```

Instala Python 3 dentro de ambos contenedores (Ansible lo necesita para ejecutar modulos):

```bash
docker exec -it server1 bash
apt update
apt install -y python3
exit

docker exec -it server2 bash
apt update
apt install -y python3
exit
```

## Comprobar la conexion y ejecutar el playbook

```bash
ansible docker -i inventory.ini -m ansible.builtin.ping
ansible-playbook -i inventory.ini playbook.yml
```

El playbook muestra el hostname y la distribucion, crea `info.txt` y los tres subdirectorios en ambos servidores, e imprime el mensaje de Ubuntu solo cuando aplica.

## Ejecucion verificada
El laboratorio tambien se ejecuta automaticamente en GitHub Actions al subir cambios a `main`. [Ver ejecucion exitosa del playbook](https://github.com/NikkoBan/Electiva2SegundoParcial/actions/runs/46745721908).

## Captura de la ejecucion
La salida real del playbook se encuentra en el enlace de GitHub Actions de arriba. Si se requiere una imagen adjunta en esta carpeta, guarda una captura de esa salida como `ansible-playbook.png` y enlazala aqui:

<!-- ![Ejecucion exitosa](ansible-playbook.png) -->

## Detener los contenedores

```bash
docker compose down
```
