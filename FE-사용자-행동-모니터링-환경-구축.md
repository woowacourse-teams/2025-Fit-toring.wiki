# GA 설정

### 페이지 방문 확인

<img width="1048" height="664" alt="ga1" src="https://github.com/user-attachments/assets/c8de5171-8633-422c-8008-adada691210e" />


### 주요 버튼 클릭 시 GA로 모니터링

- 모달이 얼마나 자주 열리는지 분석하여, 해당 필터 기능의 **활용도**를 측정하기 위해서 전문 분야 필터에 등록


---

```tsx
const handleOpenModal = () => {
    setModalOpened(true);
    ReactGA.event({
      category: 'Specialty Filter',
      action: 'Open Specialty Filter Modal',
      label: '전문 분야 필터',
    });
  };
```

<img width="1044" height="621" alt="ga2" src="https://github.com/user-attachments/assets/c82a122a-956e-47c8-9473-6bd1d07539fd" />

