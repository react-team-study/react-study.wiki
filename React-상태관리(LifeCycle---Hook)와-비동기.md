# LifeCycle 메서드

## 마운트
> DOM이 생성되고 컴포넌트가 페이지에 나타남
 
## 업데이트
> 컴포넌트 정보를 리렌더링
 - props가 바뀔 때
 - state가 바뀔 때
 - 부모 컴포넌트가 리렌더링될 때
 - this.forceUpdate()로 강제 리렌더링될 때

## 언마운트
> 컴포넌트를 DOM에서 제거

## 메서드 종류
 - render() { ... }
 - constructor(props) { ... }