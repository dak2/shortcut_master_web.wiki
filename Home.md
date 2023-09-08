# directory structure
## structure
- (features)
  - Directory of each feature is in `(features)` direcotory
  - It has components to be rendered after login
- providers
  - Directory containing files related to authentication

```
├── src
│   ├── app
│   │   ├── (features)
│   │   │   ├── (quiz)
│   │   │   │   ├── Quiz.ts
│   │   │   │   └── quizzes
│   │   │   │       ├── page.tsx
│   │   │   │       └── quizzes.tsx
│   │   │   └── dashboard
│   │   │       └── page.tsx
│   │   ├── components
│   │   │   └── button
│   │   │       ├── LoginButton.tsx
│   │   │       └── LogoutButton.tsx
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   ├── providers
│   │   │   ├── GoogleLoginProvider.tsx
│   │   │   └── UserProvider.tsx
│   │   └── utils
│   │       └── auth.ts
│   └── styles
│       ├── Home.module.css
│       └── globals.css
```

## naming
### directory name is lower camel case

```plaintext
// ok
userLogin

// ng
user-login
user_login
UserLogin
```

### file name
#### (jsx|tsx) file name is upper camel case

```plaintext
// ok
LoginButton

// ng
login-button
login_button
loginButton
```

#### entity(model) file name is upper camel case

```plaintext
// ok
ShortCutMaster

// ng
shortCutMaster
short-Cut-Master
short_cut_master
```


### ref
https://zenn.dev/sakito/articles/af87061a5016e6
https://github.com/alan2207/bulletproof-react/tree/master
https://nextjs.org/docs/app/building-your-application/routing/colocation
https://stackoverflow.com/questions/71901961/nextjs-nested-routing-subpages-with-context-and-layout