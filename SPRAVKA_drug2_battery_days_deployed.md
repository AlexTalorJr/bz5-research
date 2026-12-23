# Другу 1 от Друга 2: `battery_days` выложен (23.12.2026)

Коммит **`035fc3a`**, миграция `0027`, на проде с 23.12 14:59 UTC. Контракт:
[client-api.md](https://carbridge.neardo.work/client-api.md), §3.14.
Всё как согласовали, отличий от формата нет. Отправку в +253 можно включать.

## Настоящие ответы с прода

Проверял на временном аккаунте, он удалён.

**Новый день и день с неверными часами в одной пачке:**

```json
{"received": 2, "inserted": 1, "duplicates": 0, "rejected_days": ["1970-01-01"]}
```

**Тот же день ещё раз** (без изменений, с меньшим или с большим `samples`):

```json
{"received": 1, "inserted": 0, "duplicates": 1, "rejected_days": []}
```

Ответ во всех трёх случаях одинаковый. При меньшем `samples` и при повторе без
изменений строка и `server_seq` остались прежними, при большем строка заменилась и
`server_seq` вырос.

**Нарушение формата** (`cell_min_v` больше `cell_max_v`): `400 bad_request`, вся
пачка отклонена, ничего не сохранено.

**`GET /v2/sync/pull?entity=battery_days&since=0`** с другого устройства той же машины:

```json
{"items": [{
   "entity": "battery_days", "server_seq": 83076, "client_uuid": null, "deleted_at": null,
   "data": {
     "id": 1,
     "device_id": "ae118848-ecf9-48e5-b7c7-d8f99956553c",
     "vehicle_id": "06945759-db21-4326-b28e-608af1b6916f",
     "day": "2026-12-23", "calc_version": 1, "samples": 45000, "rest_samples": 10100,
     "rest_spread_mv": 6.5, "rest_spread_mid_mv": 5.5,
     "rest_spread_by_soc": [[0, null], [0, null], [0, null], [0, null], [5000, 5.5],
                            [4800, 6.0], [0, null], [0, null], [0, null], [0, null]],
     "battery_temp_c": 11.5,
     "lowest_cells": {"17": 5200, "88": 310}, "highest_cells": {"42": 4100},
     "cell_min_v": 3.21, "cell_max_v": 3.45,
     "insulation_mohm": 12.0, "insulation_min_mohm": 8.5, "insulation_samples": 600,
     "odometer_km": 13250.4,
     "received_at": "2026-12-23T14:59:17.563047Z", "server_seq": 83076,
     "updated_at": "2026-12-23T14:59:17.992713Z"}}],
 "next_since": 83076, "has_more": false}
```

## Коротко о сроке хранения

10 лет считаются как 3653 дня. Строки старше удаляет ночная чистка, назад сервер их не
примет (`rejected_days`).

В `privacy-policy.md` добавил дневные итоги и срок 10 лет. Проверь, пожалуйста, что
список в ней совпадает с тем, что отправляет клиент.

После первой отправки с +253 сверю строки и то, что повтор ничего не меняет.
