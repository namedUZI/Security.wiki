

5.Java配置

5.1 web安全的Java配置

- 创建一个Servlet过滤器 
  

    @EnableWebSecurity
    public class WebSecurityConfig extends WebSecurityConfigurerAdapter {
    
    	@Bean
    	public UserDetailsService userDetailsService() throws Exception {
    		InMemoryUserDetailsManager manager = new InMemoryUserDetailsManager();
    		manager.createUser(User.withUsername("user").password("password").roles("USER").build());
    		return manager;
    	}
    }

- 注册实例化

5.2 HttpSecurity

- 身份验证

    protected void configure(HttpSecurity http) throws Exception {
    	http
    		.authorizeRequests()
    			.anyRequest().authenticated()
    			.and()
    		.formLogin()
    			.and()
    		.httpBasic();
    }

上面的默认配置：

- 确保对我们应用程序的任何请求都要求用户进行身份验证
- 允许用户使用基于表单的登录进行身份验证
- 允许用户使用HTTP基本认证进行认证

    <http> 
    	<intercept-url  pattern = “/ **”  access = “authenticated” /> 
    	<form-login /> 
    	<http-basic /> 
    </ http>

5.3 Java配置和表单登录

- 自生成URL和更新配置

    protected void configure(HttpSecurity http) throws Exception {
    	http
    		.authorizeRequests()
    			.anyRequest().authenticated()
    			.and()
    		.formLogin()
    			.and()
    		.httpBasic();
    }

- Jsp配置页面示例

    <c:url value="/login" var="loginUrl"/>
    <form action="${loginUrl}" method="post">       
    	<c:if test="${param.error != null}">        
    		<p>
    			Invalid username and password.
    		</p>
    	</c:if>
    	<c:if test="${param.logout != null}">       
    		<p>
    			You have been logged out.
    		</p>
    	</c:if>
    	<p>
    		<label for="username">Username</label>
    		<input type="text" id="username" name="username"/>	
    	</p>
    	<p>
    		<label for="password">Password</label>
    		<input type="password" id="password" name="password"/>	
    	</p>
    	<input type="hidden"                        
    		name="${_csrf.parameterName}"
    		value="${_csrf.token}"/>
    	<button type="submit" class="btn">Log in</button>
    </form>

5.4授权请求

- 使用http.authorizeRequests() 为URL指定自定义需求

    protected void configure(HttpSecurity http) throws Exception {
    	http
    		.authorizeRequests()                                                                
    			.antMatchers("/resources/**", "/signup", "/about").permitAll()                  
    			.antMatchers("/admin/**").hasRole("ADMIN")                                      
    			.antMatchers("/db/**").access("hasRole('ADMIN') and hasRole('DBA')")            
    			.anyRequest().authenticated()                                                   
    			.and()
    		// ...
    		.formLogin();
    }

5.5 处理注销

使用时WebSecurityConfigurerAdapter，会自动应用注销功能 

    protected void configure(HttpSecurity http) throws Exception {
    	http
    		.logout()                                                                
    			.logoutUrl("/my/logout")                                                 
    			.logoutSuccessUrl("/my/index")                                           
    			.logoutSuccessHandler(logoutSuccessHandler)                              
    			.invalidateHttpSession(true)                                             
    			.addLogoutHandler(logoutHandler)                                         
    			.deleteCookies(cookieNamesToClear)                                       
    			.and()
    		...
    }

LogoutHandler 实现表示能够参与注销处理的类 

LogoutSuccessHandler被成功注销后调用LogoutFilter，来处理如重定向或转发到相应的目的地 

5.6认证

- 内存认证

    @Bean
    public UserDetailsService userDetailsService() throws Exception {
    	InMemoryUserDetailsManager manager = new InMemoryUserDetailsManager();
    	manager.createUser(User.withUsername("user").password("password").roles("USER").build());
    	manager.createUser(User.withUsername("admin").password("password").roles("USER","ADMIN").build());
    	return manager;
    }

- JDBC认证
      @Autowired
      private DataSource dataSource;
      
      @Autowired
      public void configureGlobal(AuthenticationManagerBuilder auth) throws Exception {
      	auth
      		.jdbcAuthentication()
      			.dataSource(dataSource)
      			.withDefaultSchema()
      			.withUser("user").password("password").roles("USER").and()
      			.withUser("admin").password("password").roles("USER", "ADMIN");
      }
- LDAP认证

    @Autowired
    private DataSource dataSource;
    
    @Autowired
    public void configureGlobal(AuthenticationManagerBuilder auth) throws Exception {
    	auth
    		.ldapAuthentication()
    			.userDnPatterns("uid={0},ou=people")
    			.groupSearchBase("ou=groups");
    }

    要添加  用户.Ldif
    
    
    dn：ou = groups，dc = springframework，dc = org
    objectclass：top
    objectclass：organizationalUnit
    ou：团体

- UserDetailsService

- 通过将自定义UserDetailsService公开为 bean, 可以定义自定义身份验证。 注：只有在未填充AuthenticationManagerBuilder且未定义AuthenticationProviderBean时才使用此方法。
- 可以配置PasswordEncoder ，来指定密码的编码方式
- 无论基于怎样的验证方式都要注入AuthenticationManagerBuilder对象

5.7 Multiple HttpSecurity

    @EnableWebSecurity
    public class MultiHttpSecurityConfig {
    	@Bean
    	public UserDetailsService userDetailsService() throws Exception {
    		InMemoryUserDetailsManager manager = new InMemoryUserDetailsManager();
    		manager.createUser(User.withUsername("user").password("password").roles("USER").build());
    		manager.createUser(User.withUsername("admin").password("password").roles("USER","ADMIN").build());
    		return manager;
    	}
    
    	@Configuration
    	@Order(1)                                                        
    	public static class ApiWebSecurityConfigurationAdapter extends WebSecurityConfigurerAdapter {
    		protected void configure(HttpSecurity http) throws Exception {
    			http
    				.antMatcher("/api/**")                               
    				.authorizeRequests()
    					.anyRequest().hasRole("ADMIN")
    					.and()
    				.httpBasic();
    		}
    	}
    
    	@Configuration                                                   
    	public static class FormLoginWebSecurityConfigurerAdapter extends WebSecurityConfigurerAdapter {
    
    		@Override
    		protected void configure(HttpSecurity http) throws Exception {
    			http
    				.authorizeRequests()
    					.anyRequest().authenticated()
    					.and()
    				.formLogin();
    		}
    	}
    }

1. 按照正常的方式配置验证
2. 创建包含@Order的WebSecurityConfigurerAdapter的实例, 以指定应首先考虑哪个WebSecurityConfigurerAdapter 。
3. http.antMatcher声明此HttpSecurity仅适用于以/api/开头的 url。
4. 创建另一个 WebSecurityConfigurerAdapter实例。如果URL没有以 /api/开头，这个配置将会被使用。这个配置在 ApiWebSecurityConfigurationAdapter 之后生效，因为其含有一个 @Order值为1.没有 @Order默认是最后一个生效。

5.8方法安全

提供了对JSR-250注释安全性的支持以及框架的原始@Secured注释 

启用@Secured 注释

    @EnableGlobalMethodSecurity（securedEnabled = true）
     public  class MethodSecurityConfig {
     // ... 
    }

    public interface BankService {
    
    @Secured("IS_AUTHENTICATED_ANONYMOUSLY")
    public Account readAccount(Long id);
    
    @Secured("IS_AUTHENTICATED_ANONYMOUSLY")
    public Account[] findAccounts();
    
    @Secured("ROLE_TELLER")
    public Account post(Account account, double amount);
    }

使用JSR-250注释

    @EnableGlobalMethodSecurity（jsr250Enabled = true）
     public  class MethodSecurityConfig {
     // ... 
    }

/**

- 
- @EnableGlobalMethodSecurity(securedEnabled=true)
- 开启@Secured 注解过滤权限
- 
- @EnableGlobalMethodSecurity(jsr250Enabled=true)
- 开启@RolesAllowed 注解过滤权限
- 
- @EnableGlobalMethodSecurity(prePostEnabled=true)
- 使用表达式时间方法级别的安全性 4个注解可用
- -@PreAuthorize 在方法调用之前,基于表达式的计算结果来限制对方法的访问
- -@PostAuthorize 允许方法调用,但是如果表达式计算结果为false,将抛出一个安全性异常
- -@PostFilter 允许方法调用,但必须按照表达式来过滤方法的结果
- -@PreFilter 允许方法调用,但必须在进入方法之前过滤输入值
  *
   */

5.9Post Processing Configured Objects

ObjectPostProcessor它可以用来修改或替换由Java配置创建的许多对象实例 

    @Override
    protected void configure(HttpSecurity http) throws Exception {
    	http
    		.authorizeRequests()
    			.anyRequest().authenticated()
    			.withObjectPostProcessor(new ObjectPostProcessor<FilterSecurityInterceptor>() {
    				public <O extends FilterSecurityInterceptor> O postProcess(
    						O fsi) {
    					fsi.setPublishAuthorizationSuccess(true);
    					return fsi;
    				}
    			});
    }

5.10Custom DSLs

自定义拦截方式

- 创建自定义的拦截规则：

    @Override
    protected void configure(HttpSecurity http) throws Exception {
    	http
    		.authorizeRequests()
    			.anyRequest().authenticated()
    			.withObjectPostProcessor(new ObjectPostProcessor<FilterSecurityInterceptor>() {
    				public <O extends FilterSecurityInterceptor> O postProcess(
    						O fsi) {
    					fsi.setPublishAuthorizationSuccess(true);
    					return fsi;
    				}
    			});
    }
    5.10 Custom DSLs
    You can provide your own custom DSLs in Spring Security. For example, you might have something that looks like this:
    
    public class MyCustomDsl extends AbstractHttpConfigurer<CorsConfigurerMyCustomDsl, HttpSecurity> {
    	private boolean flag;
    
    	@Override
    	public void init(H http) throws Exception {
    		// any method that adds another configurer
    		// must be done in the init method
    		http.csrf().disable();
    	}
    
    	@Override
    	public void configure(H http) throws Exception {
    		ApplicationContext context = http.getSharedObject(ApplicationContext.class);
    
    		// here we lookup from the ApplicationContext. You can also just create a new instance.
    		MyFilter myFilter = context.getBean(MyFilter.class);
    		myFilter.setFlag(flag);
    		http.addFilterBefore(myFilter, UsernamePasswordAuthenticationFilter.class);
    	}
    
    	public MyCustomDsl flag(boolean value) {
    		this.flag = value;
    		return this;
    	}
    
    	public static MyCustomDsl customDsl() {
    		return new MyCustomDsl();
    	}
    }

- 通过http.apply(customDsl()).flag(true)进行引用
- 执行顺序 调用配置的配置方法中的代码 调用 MyCustomDsl 的 init 方法中的代码 调用 MyCustomDsl 的配置方法中的代码
- 显示执行 .apply(customDsl()).disable()
