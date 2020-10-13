Welcome to the kube-resource-report wiki!

1. download CSV from https://www.ec2instances.info/, select the region you need and monthly price
2. execute the command
```
export REGION="ap-southeast-1"; q -d, -H  "select '$REGION', \"API Name\" as name,REPLACE(\"Linux On Demand cost\",' monthly','') as cost  from ./$REGION.csv where cost not like '%unavailable%'" >> output.csv
export REGION="us-west-2"; q -d, -H  "select '$REGION', \"API Name\" as name,REPLACE(\"Linux On Demand cost\",' monthly','') as cost  from ./$REGION.csv where cost not like '%unavailable%'" >> output.csv
export REGION="ap-northeast-1"; q -d, -H  "select '$REGION', \"API Name\" as name,REPLACE(\"Linux On Demand cost\",' monthly','') as cost  from ./$REGION.csv where cost not like '%unavailable%'" >> output.csv
cat output.csv| sed 's/\$//g' |pbcopy
```
3. update `aws-ec2-costs-monthly.csv` accordingly