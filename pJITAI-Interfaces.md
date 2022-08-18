# REST API Protocol

## Decision

POST (e.g. https://pJITAI.md2k.org/api/8d19ac0e-4ab8-4be9-bb41-30da34b08b07/decision)

BODY
```json
{
    'timestamp': '2022-06-01T08:30:00-05:00',
    'user_id': 'user_0',
    'values': [{
        'name': 'step_count',
        'value': 24
    }]
}
```

RESPONSE
```json
{
    'selection': 'Offer Encouragement',
    'status_code': 'SUCCESS',
    'status_message': 'Decision made successfully',
    'timestamp': '2022-08-17T16:40:59.515433-05:00',
    'user_id': 'user_0'
}
```

## Upload

POST (e.g. https://pJITAI.md2k.org/api/8d19ac0e-4ab8-4be9-bb41-30da34b08b07/upload)

BODY
```json
{
    'decision': 1,
    'decision_timestamp': '2022-06-01T08:30:00-05:00',
    'proximal_outcome': 45,
    'proximal_outcome_timestamp': '2022-06-01T09:00:00-05:00',
    'timestamp': '2022-06-01T09:05:00-05:00',
    'user_id': 'user_0',
    'values': [{
        'name': 'step_count',
        'value': 229
    }]
}
```

RESPONSE

```json
{
    'status_code': 'SUCCESS',
    'status_message': 'Data uploaded for model 028fa04c-943d-4ae3-9885-55b4bdf4337e'
}
```

## Update

POST (e.g. https://pJITAI.md2k.org/api/8d19ac0e-4ab8-4be9-bb41-30da34b08b07/update)

RESPONSE
```json
{
    'status_code': 'SUCCESS',
    'status_message': 'Background update proceedure has been started.'
}
```

# Algorithm Protocol

