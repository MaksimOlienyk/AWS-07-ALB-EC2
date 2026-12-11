# 7. Application Load Balancer і дві EC2

Дві EC2 у різних зонах доступності відповідають `A` та `B`. HTTP на EC2 дозволено лише з ALB. Target group використовує round robin.

Перед запуском потрібні AWS CLI v2, Terraform та авторизований AWS-профіль. Виберіть профіль через `AWS_PROFILE`. Регіон за замовчуванням — `us-east-1`. За EC2, диски й ALB може нараховуватися оплата. [Ціни EC2](https://aws.amazon.com/ec2/pricing/), [ціни Elastic Load Balancing](https://aws.amazon.com/elasticloadbalancing/pricing/).

```sh
terraform init
terraform apply
```

```sh
aws elbv2 wait target-in-service \
  --target-group-arn "$(terraform output -raw target_group_arn)" \
  --region "$(terraform output -raw region)"
url=$(terraform output -raw url)
for n in $(seq 1 12); do
  printf '%02d ' "$n"
  curl -fsS "$url"
done
```

Зробіть знімок серії запитів, де видно обидві відповіді. Точна послідовність залежить від того, який вузол ALB обробляє запит.

## Видалення ресурсів

Після демонстрації виконайте `terraform destroy` у цьому каталозі. Виконуйте команду лише для стану цього навчального проєкту.

## Підтвердження роботи

- [Чергування A і B через одне HTTP-з’єднання](evidence/responses.png)
