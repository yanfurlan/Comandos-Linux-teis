# 📘 Documentação de Comandos Linux Úteis e Avançados para DBAs

## 🔹 1. Gerenciamento de Processos
Essenciais para monitorar e controlar instâncias do banco de dados.

```bash
ps -ef | grep pmon      # Lista processos do Oracle
ps -ef | grep mysqld    # Lista processos do MySQL
pstree -p | less        # Exibe árvore de processos
kill -9 <PID>           # Mata processo específico
top                     # Verifica uso de CPU e memória em tempo real
htop                    # Versão melhorada do top (se instalado)
```

---

## 🔹 2. Monitoramento de Recursos
Identificação de gargalos em CPU, memória, I/O e rede.

```bash
free -m                # Uso de memória
pidstat -u -p <PID> 1  # Uso de CPU por processo
iostat -x 1            # Estatísticas de I/O de disco
iotop                  # Monitora atividades de disco em tempo real
df -hT                 # Estatísticas de uso de arquivos/discos
df -i                  # Verifica uso de inodes
sar -n DEV 1           # Estatísticas de rede
```

---

## 🔹 3. Gerenciamento de Arquivos e Diretórios

```bash
ls -lhS                             # Lista arquivos por tamanho
du -sh * | sort -h                  # Lista diretórios ocupando mais espaço
find . -type f -exec du -h {} + | sort -rh | head -n 10  # 10 maiores arquivos
grep -i "error" /u01/app/oracle/diag/rdbms/*/*/alert*.log  # Busca erros
tar -czvf logs_backup.tar.gz /u01/app/oracle/diag/rdbms/*/*/alert*.log  # Compacta logs
```

---

## 🔹 4. Redirecionamento e Manipulação de Logs

```bash
ls -lh > saida.txt          # Redireciona saída para arquivo
ls -lh >> saida.txt         # Acrescenta saída ao arquivo
tail -f alert_ORCL.log      # Últimos registros em tempo real
tail -n 100 mysqld.log      # Exibe últimas 100 linhas
grep "ORA-" alert_ORCL.log  # Filtra erros ORA-
```

---

## 🔹 5. Rede e Conectividade

```bash
ping <host>              # Testa conectividade
nc -zv <host> 1521       # Testa conexão Oracle
nc -zv <host> 3306       # Testa conexão MySQL
ss -tulnp                # Verifica portas abertas
iftop                    # Estatísticas de tráfego de rede
```

---

## 🔹 6. Segurança e Permissões

```bash
cat /etc/passwd                       # Lista usuários
cat /etc/group                        # Mostra grupos
chown oracle:oinstall /u01/app/oracle -R   # Altera dono
chmod 750 /u01/app/oracle             # Altera permissões
ls -l                                 # Verifica permissões
```

---

## 🔹 7. Backup e Restauração

```bash
cp -r /u01/app/oracle/oradata /backup/      # Copia recursivamente
rsync -av --progress /u01/app/oracle/oradata /backup/  # Backup incremental
tar -czf backup_oracle.tar.gz /u01/app/oracle/oradata  # Compacta
tar -xzf backup_oracle.tar.gz -C /u01/app/oracle/oradata  # Extrai
```

---

## 🔹 8. Scripts e Automação

```bash
#!/bin/bash
THRESHOLD=80
USAGE=$(df -h /u01 | grep -v Filesystem | awk '{print $5}' | sed 's/%//')

if [ $USAGE -gt $THRESHOLD ]; then
    echo "ALERTA: Disco /u01 acima de $THRESHOLD% de uso!" | mail -s "Alerta de Disco" dba@empresa.com
fi
```

---

## 🔹 9. Comandos Avançados

```bash
pidstat -d 1             # Identifica qual processo está usando mais I/O
pmap -x <PID>            # Verifica consumo de memória
lsof -p <PID>            # Lista arquivos abertos por processo
netstat -an | grep 1521  # Mostra conexões TCP Oracle
```

---

## 🔹 10. Ferramentas Específicas para DBAs

```bash
. oraenv                 # Oracle: ambiente
lsnrctl status           # Status listener Oracle
systemctl start mysqld   # Inicia MySQL
systemctl status mysqld  # Status MySQL
systemctl status postgresql # Status PostgreSQL
```

---

# ✅ Conclusão
Essa documentação reúne **comandos úteis e avançados para DBAs**, organizados em **monitoramento, administração, segurança, rede e automação**.  
Dominar esses comandos é essencial para **diagnosticar problemas rapidamente, otimizar o desempenho e garantir a disponibilidade do banco de dados**.
