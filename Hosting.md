Currently Go2 is hosted on Gcloud and costs $3.50 in a normal month.

[about django on shared hosting]( https://blog.umersoftwares.com/2019/09/django-shared-hosting.html)

## Shared hosting options

**asmallorange.com** - shared hosting

**Digital Ocean**
- Shared CPU hosting from [$5/month](https://www.digitalocean.com/pricing/#Compute)
  - That gets us 1 vCPU, 1 GB RAM, 25 GB SSD, 1 TB bandwidth.
  - At first, prices scale approximately linearly.
- There is a [framework](https://marketplace.digitalocean.com/apps/django) for deploying Django apps, but it looks to be using older versions.  Presumably we could update versions after installing the framework.  This comes with Postgres installed.

**Heroku**
- Free tier, but dynos spin down after 30 minutes, and they take 5-10s to come up again.
- [Hobby level](https://www.heroku.com/pricing) keeps the dyno up all the time, for $7/month.
- I don't think we can run a database in the dyno; we'd need another service.
- [One set of notes]( https://medium.com/@BennettGarner/deploying-django-to-heroku-connecting-heroku-postgres-fcc960d290d1)
- [Another set of notes](https://gist.github.com/newtonkiragu/42f2500e56d9c2375a087233587eddd0)

## Managed DB options

**[Google Cloud SQL](https://cloud.google.com/sql)**
- Managed Postgres and MySQL databases
- Pricing depends on usage, but for small amounts $10/month seems typical.

**[Amazon RDS](https://aws.amazon.com/rds/)**
- Managed Postgres, MySQL, and more
- About [$13/month](https://aws.amazon.com/rds/postgresql/pricing/?pg=pr&loc=3) for the smallest on-demand instance
  - Some discounts for reserving usage over 1- or 3-year periods.
  - I think minor additional costs for disk usage.

**Heroku**
- Managed Postgres DB
- [10K rows free, 10M rows $9/month](https://www.heroku.com/pricing#databases)
- May only be usable by Heroku applications?

**Digital Ocean**
- Managed Postgres and MySQL
- [$15/month](https://www.digitalocean.com/pricing/#Databases) for the cheapest (but still somewhat beefy) server