Welcome to the study wiki!
先分享一次 k8s client-go 接口开发的过程，希望能对大家有所帮助；避免走弯路，早点进入高效率开发的状态。

需求描述
获取所有资源数
    ---获取集群当前资源池总量，可分配量等信息。

需求分析
k8s目前无法通过接口获取资源总数信息，但是可以通过接口获取node信息（salve节点资源信息），接口如下：
/api/v1/nodes


考虑到后续会使用容器话部署管理节点，根据王圳的建议为了避免管理节点的资源的干扰通过 scheduler: "true" 识别计算节点。。。这个不在本次讨论范围内Mark一下。

找到接口
先找到clientset，接口都是通过client连接暴露出来的。
如下：


刨除废弃不用的接口，对应关系如下，这个时候就比较清晰了。。。


点开所有的目录找到node。。。这个比较坑，多看几遍熟悉了就好了。。。
找到node接口定义的代码路径：/vendor/k8s.io/client-go/kubernetes/typed/core/v1/node.go


可以看到node接口暴露的方法。
此次要用的接口是List获取Node列表，先用Get测试一下。
Get接口：
Get(name string) (*v1.Node, error)
入参是节点名称，返回是Node结构体

根据引用包找打对应的结构体定义路径：/vendor/k8s.io/client-go/pkg/api/v1/types.go

主要返回的内容在这个三个属性中，这个三个属性是又对应一个结构体。。。




如果想获取CPU数据需要定义一个接受收map。
这个map长这样  cpuMap := make(map[string]map[string]map[string]interface{})
如果使用结构体来接收、处理最终拿到数据需要花很长时间去研究源码，所以使用map来接收。

go语言就是面向结构体开发。。。

代码实现
还在摸索阶段还没有在beego中实现

package main

import (
        "fmt"
        "k8s.io/client-go/kubernetes"
        "k8s.io/client-go/rest"
        "github.com/astaxie/beego/logs"
        "encoding/json"
        "reflect"
)

func main() {
        config := rest.Config{
                Host:     "http://20.26.28.198:8080",
                Insecure: false,
        }

        logs.Info("k8s info is: %s, Insecure is: %v", config.Host, config.Insecure)
        clientset, err := kubernetes.NewForConfig(&config)

        if err != nil {
                panic(err.Error())
        }

        nodes, err := clientset.Core().Nodes().Get("csv-dcosstorage12")
        if err != nil {
                panic(err.Error())
        }
        //获取nodes的数据类型。
        fmt.Println("get type:", reflect.TypeOf(nodes))
        
        //获取nodes的内容，将结构体转json再string输出，通过http://tool.oschina.net/codeformat/json  json格式化工具可以直接查看结构体内具体数据。
        tmp, err := json.Marshal(nodes)
        fmt.Println(string(tmp))

        //转map
        oneMap := make(map[string]map[string]map[string]interface{})
        err = json.Unmarshal(tmp, &oneMap)

        //获取数据，这个获取数据的路径可以在上面的json格式化工具中得到，也可以分析结构体得到（这个太复杂），通过k8s apiserver也能拿到，应该是一致的。
        fmt.Println("CPU:",oneMap["status"]["capacity"]["cpu"])
        fmt.Println("MEM:",oneMap["status"]["capacity"]["memory"])
}

输出结果


