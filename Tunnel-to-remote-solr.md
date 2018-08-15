```
ssh -i ~/.ssh/rialto.pem -L 9999:10.0.64.135:8983 -N ec2-user@<bastion host>
```

then open https://localhost:9999/solr