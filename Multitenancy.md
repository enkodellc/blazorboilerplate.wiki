The implementation of multitenancy is based on https://www.finbuckle.com/MultiTenant.

Currently in development branch is used the host strategy:

                services.AddMultiTenant()
                .WithHostStrategy("__tenant__")
                .WithEFCoreStore<TenantStoreDbContext>()
                .WithFallbackStrategy(Settings.DefaultTenantId);