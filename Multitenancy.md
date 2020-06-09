The implementation of multitenancy is based on https://www.finbuckle.com/MultiTenant.

Currently in development branch is used the host strategy:

                services.AddMultiTenant()
                .WithHostStrategy("__tenant__")
                .WithEFCoreStore<TenantStoreDbContext>()
                .WithFallbackStrategy(Settings.DefaultTenantId);

## Setup Visual Studio for multiple bindinds

Open \src\.vs\BlazorBoilerplate\config\applicationhost.config and add these bindings:

        <site name="BlazorBoilerplate.Server" id="...">
        <application path="/" applicationPool="BlazorBoilerplate.Server AppPool">
          <virtualDirectory path="/" physicalPath="...\src\Server\BlazorBoilerplate.Server" />
        </application>
        <bindings>
           <binding protocol="http" bindingInformation="*:53414:localhost" />
           <binding protocol="http" bindingInformation="*:53414:tenant1.local" />
	       <binding protocol="http" bindingInformation="*:53414:tenant2.local" />
        </bindings>
        </site>