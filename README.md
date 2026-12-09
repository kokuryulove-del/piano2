
#!/bin/bash

while true
do
    ss -tn state established "( sport = :50000 )" |
    tail -n +2 |
    while read -r STATE RECV SEND LOCAL REMOTE
    do
        IP=${REMOTE%:*}
        echo "$IP" >> access.log
    done

    sleep 1
done


echo "接続成功" | tee -a access.log



#!/bin/bash

PORT=50000
LOG="access.log"

while true
do
    nc -l -p "$PORT" |
    while read -r METHOD PATH VERSION
    do
        if [[ "$METHOD" == "GET" ]]; then
            IP=$(echo "$SSH_CLIENT" | awk '{print $1}')
            PATH_ONLY=$(echo "$PATH" | cut -d '?' -f 1)

            echo "$IP $PATH_ONLY" >> "$LOG"
        fi

        break
    done
done


