### Writing YAML files with python

https://towardsdatascience.com/writing-yaml-files-with-python-a6a7fc6ed6c3

k8s中服务添加hosts及一键转换脚本
https://cloud.tencent.com/developer/article/1670996?

### Python代码
读取hostname和ip对应的csv文件后，生成host-values.yaml文件，然后以下命令更新集群

    helm upgrade --install dc1 configurationstore111 --values global-zookeeper-values.yaml --values host-values.yaml

```
# Yaml loaders and dumpers
import ruamel.yaml
import pandas as pd
from ruamel.yaml.main import \
    round_trip_load as yaml_load, \
    round_trip_dump as yaml_dump

# Yaml commentary
from ruamel.yaml.comments import \
    CommentedMap as OrderedDict, \
    CommentedSeq as OrderedList

# For manual creation of tokens
from ruamel.yaml.tokens import CommentToken
from ruamel.yaml.error import CommentMark
# Globals
# Number of spaces for an indent
INDENTATION = 2
# Used to reset comment objects
tsRESET_COMMENT_LIST = [None, [], None, None]

data = pd.read_csv(r"hosts.csv")

ip = data.loc[:, "ip"].tolist()
hosts = data.loc[:, "hosts"].tolist()

host_list = OrderedDict({
    "configurationstore": OrderedDict({
        "hostAliases": OrderedList([])
    })
})

for i in range(len(ip)):
    res_side = OrderedDict({
        "ip": ip[i],
        "hostnames": OrderedList([hosts[i]])
    })
    # res_side['hostAliases'].append(res_side_values)
    host_list['configurationstore']['hostAliases'].append(res_side)


# Dump the yaml file
# print(yaml_dump(shopping_list, preseve_quotes=True))
print(yaml_dump(host_list))

with open('host-values.yaml', 'w') as f:
    yaml = ruamel.yaml.YAML()
    yaml.default_style = "\""
    yaml.dump(host_list, f)
    f.close()
```