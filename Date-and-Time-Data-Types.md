This page contains information on how `pxmysql` handles MySQL Date and Time Data Types.


# Examples

## Select Date and Time data types

### Using Go SQL driver

The below code shows how to query columns which have data types such as DATETIME or TIMESTAMP. You will notice that you do not need to pass extra configuration to the Data Source Name (DSN). Defining the correct type for the destination variables is enough.

```go
package main

import (
	"context"
	"database/sql"
	"fmt"
	"log"
	"time"

	_ "github.com/golistic/pxmysql"
)

func main() {
	db, err := sql.Open("mysqlpx", "Scott:tiger@tcp(127.0.0.1:33060)/")
	if err != nil {
		log.Fatal(err)
	}
	defer func() { _ = db.Close() }()

	// we select the same column 4 times, to use in 4 different Go variables
	// CAST is trick to make the column non-nullable
	stmt := `
SELECT CREATE_TIME, CREATE_TIME, CAST(CREATE_TIME as DATETIME), CAST(CREATE_TIME AS DATE)
FROM information_schema.tables WHERE CREATE_TIME IS NOT NULL LIMIT 1`

	prep, err := db.Prepare(stmt)
	if err != nil {
		log.Fatal(err)
	}
	defer func() { _ = prep.Close() }()

	rows, err := prep.QueryContext(context.Background())
	if err != nil {
		log.Fatal(err)
	}

	for rows.Next() {
		var asTimeNullable sql.NullTime
		var asStringNullable sql.NullString
		var asTime time.Time
		var asTimeDate time.Time

		err := rows.Scan(&asTimeNullable, &asStringNullable, &asTime, &asTimeDate)
		if err != nil {
			log.Fatal(err)
		}

		fmt.Printf("Time Nullable    : %s\n", asTimeNullable.Time)
		fmt.Printf("String Nullable  : %s\n", asStringNullable.String)
		fmt.Printf("Time Not-Nullable: %v\n", asTime)
		fmt.Printf("Date Not-Nullable: %v\n", asTimeDate)
	}
}
```

The above would produce output similar to this:

```
Time Nullable    : 2023-01-24 09:36:21 +0000 UTC
String Nullable  : 2023-01-24T09:36:21Z
Time Not-Nullable: 2023-01-24 09:36:21 +0000 UTC
Date Not-Nullable: 2023-01-24 00:00:00 +0000 UTC
```
