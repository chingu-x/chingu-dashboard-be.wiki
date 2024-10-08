# OAuth
## Steps to add new Oauth providers
1. add oauth providers secrets to the `.env`
2. goto `src\config\Oauth` folder
3. add the oauth secrets types to the "OAuthConfig" interface in `oauthConfig.interface.ts`
4. add the oauth secrets to the provider under the `useFactory` in `oauthConfig.module.ts`
5. add the oauth secrets to the schema in `oauthConfig.schema.ts`

Now the env variables should type-safe and be used in the project 