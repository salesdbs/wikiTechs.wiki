# Mover diretório do docker

A configuração a seguir o guiará por um processo de alteração do local em disco de ```/var/lib/docker``` padrão para outro diretório. Existem vários motivos pelos quais você pode querer alterar o diretório padrão do docker, dos quais o mais óbvio pode ser que ficou sem espaço em disco. O guia a seguir deve funcionar para Ubuntu e Debian Linux ou qualquer outro sistema systemd. Importante seguir este guia na ordem exata de execução.

## Fazer uma copia de segurança e assuma o root
```bash
cd /lib/systemd/system
cp docker.service bkp_docker.service
sudo cp docker.service ~/bkp_docker.service
sudo su
```

Abra o arquivo ```/lib/systemd/system/docker.service``` com seu editor de texto favorito:
```bash
gedit docker.service
```

 Identifique a seguinte linha:
```bash
ExecStart=/usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock
```

e substitua por:
```bash
ExecStart=/usr/bin/dockerd -g /SEU/NOVO/LOCAL/docker -H fd:// --containerd=/run/containerd/containerd.sock
```
onde <span style="color:blue"><em>/SEU/NOVO/LOCAL/docker</em></span>, é o local escolhido do seu novo diretório do docker.

salve e pare o serviço:
```bash
systemctl stop docker
systemctl stop docker.socket 
```

Se o serviço docker for interrompido corretamente, seguinte comando do Linux não produzirá nenhuma saída:
```bash
ps aux | grep -i docker | grep -v grep
```

Se nenhuma saída foi produzida pelo comando acima, recarregue o daemon systemd:
```bash
systemctl daemon-reload
```

Depois de fazer isso,  acesse o novo diretório que você especificou acima e sincronize arquivos de dados do docker e diretórios com ```rsync``` para um novo diretório:
```bash
cd /SEU/NOVO/LOCAL/docker
rsync -aqxP /var/lib/docker/ /SEU/NOVO/LOCAL/docker
```

Agora, podemos iniciar o daemon docker com segurança:
```bash
systemctl start docker
```

Confirme se o docker é executado em um novo diretório de dados corretamente:
```bash
ps aux | grep -i docker | grep -v grep
```
A saida será algo semelhante á:
```
root       93751  0.0  0.3 1531356 76908 ?       Ssl  18:50   0:01 /usr/bin/dockerd -g SEU/NOVO/LOCAL/docker -H fd:// --containerd=/run/containerd/containerd.sock
root       93910  0.0  0.0 1148852 4188 ?        Sl   18:50   0:00 /usr/bin/docker-proxy -proto tcp -host-ip 127.0.0.1 -host-port 9432 -container-ip 192.168.16.2 -container-port 5432
```
