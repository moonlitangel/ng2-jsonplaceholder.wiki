Welcome to the ng2-jsonplaceholder wiki!

라우터 관련 이야기

```
const routes: Routes = [
  {
    path: '',
      children: [
        {
	  path: '',
	  component: QuizCategoryComponent,
	  children: [
	    { path: 'smallcat', component: QuizTableComponent },
	    { path: '', component: QuizComponent }
	  ]
	}
      ]
    }
];
```

라우터의 자식을 만들때에는 path가 공백인 컴포넌트가 존재해야한다. (직접 child 컴포넌트로 접근하지 않고 부모로 부터 접근을 하기 위해서 필요함)

children 의 path로 바로 접근 할때에는 공백인 컴포넌트는 없어도 된다.
