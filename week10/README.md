# 10주차: 쿠버네티스_배포와_서비스

## 1.replicas를 5로 늘리고kubectl get pods 결과 캡처
![결과 캡쳐](pods.png)

## 2.서비스를 통과한 요청에서 서로 다른 Podhostname기록
![podhost기록](hostname.png)

## 3. Pod하나를 강제 삭제 후 자동으로 되살아나는 것 확인
![삭제 후 확인](delete.png)

## 4,5.  v1 → v2 롤링 업데이트 후 kubectl rollout history 결과 기록 및 롤백수행
![롤링 업데이트, 롤백](rolling.png)
