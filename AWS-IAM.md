# AWS-IAM
여기서 배포할 때 CodeDeploy서비스를 이용해 jar파일을 전달하기 위해서 먼저 s3을 ci도구와 연동이 필요합니다. **(CodeDeploy는 저장 기능이 없기 때문)** 
<br/><br/>
> **Circle CI가 AWS의 S3와 CodeDeploy에도 접근할 수 있도록 해보겠습니다.**

### S3
- 일종의 파일 서버
- 이미지 파일을 비롯한 정적 파일들을 관리하거나 배포 파일들을 관리하는 등의 기능을 지원
### CodeDeploy
- CodeDeploy는 깃허브 코드를 가져오는 기능을 지원하기 때문에 빌드도 하고 배포도 할 수 있지만, 그러면 CodeDeploy가 모든 것을 하게 될 떈 항상 빌드를 하게 되니 확장성이 많이 떨어짐

- 빌드와 배포가 분리되어 있으면 예전에 빌드되어 만들어진 jar를 재사용하면 되기 때문에 분리하는 것을 추천

--------
> 일반적으로 AWS 서비스에 외부 서비스가 접근할 수 없기 때문에 접근 가능한 권한을 가진 key를 생성해서 사용해야함  
> AWS에서는 이러한 인증과 관련된 기능을 제공하는 서비스로 IAM(Identity and Access Management)를 제공  
> IAM을 통해 CI도구가 AWS의 S3와 CodeDeploy에 접근할 수 있도록 함  
-----------
## 1. IAM 사용자 추가 후 엑세스 유형 선택

![aws-IAM-01](https://github.com/hwanyyy/hwanyyy.github.io/blob/master/assets/images/aws-IAM-01.png)

## 2. 사용자 권한 설정  
S3권한 및 CodeDeploy권한 설정  
권한도 S3와 CodeDeploy를 분리해서 관리하기도 하지만 여기서는 합쳐서 관리

![aws-IAM-02-1](https://github.com/hwanyyy/hwanyyy.github.io/blob/master/assets/images/aws-IAM-02-1.png)
![aws-IAM-02-2](https://github.com/hwanyyy/hwanyyy.github.io/blob/master/assets/images/aws-IAM-02-2.png)
![aws-IAM-02-3](https://github.com/hwanyyy/hwanyyy.github.io/blob/master/assets/images/aws-IAM-02-3.png)

## 3.  태그등록
태그는 Name값을 지정
![aws-IAM-03](https://github.com/hwanyyy/hwanyyy.github.io/blob/master/assets/images/aws-IAM-03.png)

## 4. 권한 최종 확인
![aws-IAM-04](https://github.com/hwanyyy/hwanyyy.github.io/blob/master/assets/images/aws-IAM-04.png)

## 5. access key 확인
![aws-IAM-05](https://github.com/hwanyyy/hwanyyy.github.io/blob/master/assets/images/aws-IAM-05.png)
