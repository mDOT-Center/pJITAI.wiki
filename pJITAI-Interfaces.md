# REST API Protocol

## Decision

POST (e.g. https://pJITAI.md2k.org/api/8d19ac0e-4ab8-4be9-bb41-30da34b08b07/decision)

BODY
```json
{
    "timestamp": "2022-06-01T08:30:00-05:00",
    "user_id": "user_0",
    "values": [{
        "name": "step_count",
        "value": 24
    }]
}
```

RESPONSE
```json
{
    "selection": "Offer Encouragement",
    "status_code": "SUCCESS",
    "status_message": "Decision made successfully",
    "timestamp": "2022-08-17T16:40:59.515433-05:00",
    "user_id": "user_0"
}
```

## Upload

POST (e.g. https://pJITAI.md2k.org/api/8d19ac0e-4ab8-4be9-bb41-30da34b08b07/upload)

BODY
```json
{
    "decision": 1,
    "decision_timestamp": "2022-06-01T08:30:00-05:00",
    "proximal_outcome": 45,
    "proximal_outcome_timestamp": "2022-06-01T09:00:00-05:00",
    "timestamp": "2022-06-01T09:05:00-05:00",
    "user_id": "user_0",
    "values": [{
        "name": "step_count",
        "value": 229
    }]
}
```

RESPONSE

```json
{
    "status_code": "SUCCESS",
    "status_message": "Data uploaded for model 028fa04c-943d-4ae3-9885-55b4bdf4337e"
}
```

## Update

POST (e.g. https://pJITAI.md2k.org/api/8d19ac0e-4ab8-4be9-bb41-30da34b08b07/update)

RESPONSE
```json
{
    "status_code": "SUCCESS",
    "status_message": "Background update proceedure has been started."
}
```

# Algorithm Protocol

## Data Access
Retrieve stored data as a Pandas DataFrame

```
data = get_data(algo_id=self.uuid)

      id user_id                             algo_uuid    upload_timestamp   decision_timestamp proximal_outcome_timestamp  decision  proximal_outcome  step_count step_count_validation_status_code
0    451  user_0  028fa04c-943d-4ae3-9885-55b4bdf4337e 2022-08-18 13:21:02  2022-06-01 08:30:00        2022-06-01 09:00:00         1              45.0         229                           SUCCESS
1    452  user_1  028fa04c-943d-4ae3-9885-55b4bdf4337e 2022-08-18 13:21:02  2022-06-01 08:30:00        2022-06-01 09:00:00         0             110.0         753                           SUCCESS
2    453  user_2  028fa04c-943d-4ae3-9885-55b4bdf4337e 2022-08-18 13:21:02  2022-06-01 08:30:00        2022-06-01 09:00:00         1              38.0         122                           SUCCESS
3    454  user_3  028fa04c-943d-4ae3-9885-55b4bdf4337e 2022-08-18 13:21:02  2022-06-01 08:30:00        2022-06-01 09:00:00         1               6.0           1                           SUCCESS
4    455  user_4  028fa04c-943d-4ae3-9885-55b4bdf4337e 2022-08-18 13:21:02  2022-06-01 08:30:00        2022-06-01 09:00:00         1              15.0          13                           SUCCESS
..   ...     ...                                   ...                 ...                  ...                        ...       ...               ...         ...                               ...
495   46  user_5  028fa04c-943d-4ae3-9885-55b4bdf4337e 2022-08-16 12:11:04  2022-06-01 20:00:00        2022-06-01 20:30:00         1               8.0           4                           SUCCESS
496   47  user_6  028fa04c-943d-4ae3-9885-55b4bdf4337e 2022-08-16 12:11:04  2022-06-01 20:00:00        2022-06-01 20:30:00         1              60.0         398                           SUCCESS
497   48  user_7  028fa04c-943d-4ae3-9885-55b4bdf4337e 2022-08-16 12:11:04  2022-06-01 20:00:00        2022-06-01 20:30:00         1               8.0           5                           SUCCESS
498   49  user_8  028fa04c-943d-4ae3-9885-55b4bdf4337e 2022-08-16 12:11:04  2022-06-01 20:00:00        2022-06-01 20:30:00         0              25.0          85                           SUCCESS
499   50  user_9  028fa04c-943d-4ae3-9885-55b4bdf4337e 2022-08-16 12:11:04  2022-06-01 20:00:00        2022-06-01 20:30:00         1               5.0           1                           SUCCESS

[500 rows x 10 columns]
```
Your algorithm can them utilize this dataframe for any processing necessary to update your algorithm's tuning parameters.



## Decision

Method Parameters:
- user_id (string): The user_id provided by the calling client.  This should be specific to the user a decision should be made for.

- tuned_params (pandas.DataFrame): A DataFrame consisting of a single row containing the stored parameters from the `Update` method. This should always be a single row.

```
Tuned Parameters Example DataFrame

   total_step_count  most_recent_step_count
0              2688                     299
```

- input_data (pandas.DataFrame): A DataFrame containing the input data. Columns are determined by the algorithm defination along with any validation metadata added.  This should always be a single row.

```
Input Data Example DataFrame with Validation Metadata as Columns

  step_count step_count_validation_status_code
0         24                           SUCCESS
```



RETURN (Pandas DataFrame)
```
                          timestamp user_id  selection status_code              status_message
0  2022-08-18T12:48:03.231825-05:00  user_0  Headspace     SUCCESS  Decision made successfully
```
## Update
Responsible for processing stored data and generating individualized tuned parameter that the `Decision` method needs.  You can use the data access methods above to load in data for this operation.

RETURN (Pandas DataFrame) - This data frame is the expected return structure where `timestamp` and `user_id` are required.  Any additional field are up to you and can be named however you want.  These fields will be made available as DataFrame columns in the `Decision` method.
```
                          timestamp user_id most_recent_step_count total_step_count
0  2022-08-18T13:21:03.240100-05:00  user_0                      5             6320
1  2022-08-18T13:21:03.240100-05:00  user_1                    463            21170
2  2022-08-18T13:21:03.240100-05:00  user_2                    299             4480
3  2022-08-18T13:21:03.240100-05:00  user_3                    728            15710
4  2022-08-18T13:21:03.240100-05:00  user_4                      0              420
5  2022-08-18T13:21:03.240100-05:00  user_5                      4            15850
6  2022-08-18T13:21:03.240100-05:00  user_6                    398            10190
7  2022-08-18T13:21:03.240100-05:00  user_7                      5              390
8  2022-08-18T13:21:03.240100-05:00  user_8                     85            10130
9  2022-08-18T13:21:03.240100-05:00  user_9                      1             5790
```