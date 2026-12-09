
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
