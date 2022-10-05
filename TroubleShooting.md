# 🖥FE

<mark>형광펜</mark>
`볼드`

<span style="color:red">

빨강 글씨

Red Font

</span>

***


# 💻BE
### <details> <summary>CI/CD적용</summary> <div markdown="1">  
<Br>

## `문제상황`

#### 3명이서 하나의 서버를 이용하는데 서버 주인이 매번 코드를 다 받아서 빌드와 배포를 하는 것이 비효율적 Filezila를 통해 수동 배포 시 서버 주인이 자리 비웠을 시 에러 수정 후 재배포가 불가능함 
![image](https://user-images.githubusercontent.com/109066785/194140132-8f245b4b-ca81-4627-92c0-5ee141e15ad3.png)


## `의견조율`
#### Github Actions은 Github 저장소를 기반으로 Workflow를 자동화하여 저장소에서 발생하는 
다양한 이벤트를 기반으로 직접 원하는 workflow를 만들 수 있음
Jenkins는 Github Actions보다 유연하지만 서버를 따로 설치해야 하고 
설정이 복잡하며 비용이 발생함
![image](https://user-images.githubusercontent.com/109066785/194140063-69d651af-e09e-478c-b1f6-086830d38926.png)


## `의견결정`
#### 규모가 크지 않은 이번 프로젝트에서는 Github Action를 사용하기로 결정
![image](https://user-images.githubusercontent.com/109066785/194139988-ccd9f2da-a6a0-4b8d-8c6a-f3697ae71873.png)

## `적용`
![gitaction](https://user-images.githubusercontent.com/109066785/194140866-c9201729-1732-41af-8a5b-0d446109f567.PNG)





</div> </details>