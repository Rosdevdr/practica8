# Practica 8: Ansible + Docker

## Estructura
```
practica-8/
├── Dockerfile
├── docker-compose.yml
├── inventario.ini
├── ansible.cfg
└── playbook.yml
```

## Pasos

### 1. Levantar los 5 servidores (Windows - PowerShell)
```bash
docker compose up -d --build
```

### 2. Instalar WSL y Ansible (Windows - PowerShell como Administrador)
```bash
wsl --install
```
Reinicia el PC, luego abre Ubuntu desde el menú inicio y ejecuta:
```bash
sudo apt update && sudo apt install ansible sshpass -y
```

### 3. Copiar archivos a WSL
Desde Ubuntu WSL navega a la carpeta del proyecto:
```bash
cd /mnt/c/Users/jesus/OneDrive/Documentos/practica-8
```

### 4. Verificar conexion con los servidores
```bash
ansible servidores -m ping
```

### 5. Ejecutar el playbook
```bash
ansible-playbook playbook.yml
```
