## Description
폰트, 공통 css 관련하여 공지드립니다. 

### 폰트

**기본 폰트** 

- 따로 적용하지 않아도 사용할수있도록 body로 지정해놨습니다.

```
@layer base {
  body {
    @apply font-main;
  }
}
```


**글자 굵기 바꾸는법** 
- 필요한 굵기의 클래스명으로 변경하여 사용하시면 됩니다.
- regular: '400'
- medium: '500'
- bold: '700'

예시
```
 <p className="font-regular"></p>
```


**폰트 사이즈** 

- 필요한 폰트사이즈의 클래스명으로 변경하여 사용하시면 됩니다.

예시
```
 <p className="text-h1"></p>
 ```

- ->  ex) text-(h1/h2/h3/h4...........)

        h1: ['60px', { lineHeight: '135%', letterSpacing: '-1%' }],
        h2: ['48px', { lineHeight: '135%', letterSpacing: '-1%' }],
        h3: ['28px', { lineHeight: '135%', letterSpacing: '-1%' }],
        h4: ['24px', { lineHeight: '135%', letterSpacing: '-1%' }],
        h5: ['20px', { lineHeight: '135%', letterSpacing: '-1%' }],
        subtitle1: ['18px', { lineHeight: '135%', letterSpacing: '-1%' }],
        subtitle2: ['16px', { lineHeight: '135%', letterSpacing: '-1%' }],
        subtitle3: ['14px', { lineHeight: '135%', letterSpacing: '-1%' }],
        body1: ['18px', { lineHeight: '150%', letterSpacing: '-1%' }],
        body2: ['16px', { lineHeight: '150%', letterSpacing: '-1%' }],
        body3: ['14px', { lineHeight: '150%', letterSpacing: '-1%' }],
        body4: ['13px', { lineHeight: '150%', letterSpacing: '-1%' }],
        overline1: ['14px', { lineHeight: '150%', letterSpacing: '-1%' }],
        overline2: ['12px', { lineHeight: '150%', letterSpacing: '-1%' }],
        caption1: ['14px', { lineHeight: '150%', letterSpacing: '-1%' }],
        caption2: ['12px', { lineHeight: '150%', letterSpacing: '-1%' }]


###  컬러
-  클레스명 추가하여 사용하시면 됩니다.
- ex) 텍스트 변경: text-(main또는 sub또는 neutral)-(숫자),  배경색 변경 : bg-(main또는 sub또는 neutral)-(숫자)


예시
 ```
<p className="text-main-500"></p>
 ```


![20240726_172612](https://github.com/user-attachments/assets/0b17e93b-d992-4646-88de-a15735ca5bfa)