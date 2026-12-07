캐시 주소 문제 푸는 공식
```
① 블록 주소 = byte 주소 ÷ 블록 크기(바이트)     → 몫
② index    = 블록 주소 mod 캐시 블록 수        → 나머지
③ tag      = 블록 주소 ÷ 캐시 블록 수          → 몫
```
블록 크기를 키우거나 set-associative 캐시로 바꿀 때도 그대로 쓰면 됨
(블록 크기와 블록 수(set-associative에서는 set 수)만 바꿔서)


바이트 오프셋 = 블록 안에서 몇 번째 바이트인가 = log₂(블록 바이트 수)
```
바이트 오프셋 = log₂(블록 바이트 수)
set 수       = 블록 수 ÷ n         (DM은 n=1, FA는 set 1개)
index        = log₂(set 수)
tag          = 32 − index − 바이트 오프셋
```

![[Pasted image 20261207210550.png]]