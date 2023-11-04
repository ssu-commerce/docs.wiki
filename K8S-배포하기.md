# K8S 배포하기

## Setting
### secret 파일 생성하기
ssu-commerce-core 의존성을 받기 위해 secret 을 생성해야합니다.

```
# $TOKEN 을 github token 으로 대체합니다.
$ echo -n "chohanjoo:$TOKEN" | base64
abcdeEfg
$ echo -n  '{"auths":{"ghcr.io":{"auth":"abcdeEfg"}}}' | base64
+bbde=bnnn
```

```
# vim dockerconfigjson.yaml
kind: Secret
type: kubernetes.io/dockerconfigjson
apiVersion: v1
metadata:
  name: dockerconfigjson-github-com
  labels:
    app: ssu-commerce
data:
  .dockerconfigjson: +bbde=bnnn

$ kubectl create -f dockerconfigjson.yaml -n ssu-commerce
```

`values.yaml` 의 `imagePullSecrets` 에 명시합니다.

```
imagePullSecrets: [{ name: dockerconfigjson-github-com }]
```

<br/>

## helm chart 작성하기

1. [helm chart](https://github.com/ssu-commerce/helm-charts/tree/main/chart/ssu-commerce) 를 작성합니다.  
    1.1. `Chart.yaml` 의 version 을 수정해주세요.  
2. package 로 만든 후 helm repo 에 등록합니다.

```
helm package chart/ssu-commerce
mv ssu-commerce-0.1.0.tgz
helm repo index ./stable
```

<br/>

## helm repo 적용하기

```
helm repo update
helm upgrade ssu-commerce github-stable/ssu-commerce -n ssu-commerce

# upgrade 가 안되면...
helm delete ssu-commerce -n ssu-commerce
helm install ssu-commerce github-stable/ssu-commerce -n ssu-commerce
```

# REF
https://stackoverflow.com/questions/62901288/how-to-use-imagepullsecrets-in-helm-3
https://dev.to/asizikov/using-github-container-registry-with-kubernetes-38fb
https://happycloud-lee.tistory.com/5
https://devocean.sk.com/blog/techBoardDetail.do?ID=163262