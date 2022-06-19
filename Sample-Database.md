If you would like to use the same sample data we used with the application, you can create a local PostgreSQL database and connect it.

For connecting you need to update the db_settings in the config folder. 

## Create Tables

```
CREATE TABLE userAccount (
        accountID        serial PRIMARY KEY,
        timestamp        TIMESTAMP NOT NULL
);

CREATE TABLE userPassword (
    passwordID       serial PRIMARY KEY,
    accountID        INT NOT NULL,
    passwordHash     VARCHAR(40) NOT NULL,
    timestamp        TIMESTAMP NOT NULL,
    FOREIGN KEY      (accountID)
        REFERENCES       userAccount (accountID)
        ON DELETE CASCADE
);

CREATE TABLE personalData (
    personalDataID       serial PRIMARY KEY,
    accountID        INT CHECK (accountID > 0) NOT NULL,
    firstName           VARCHAR(30) NOT NULL,
    lastName         VARCHAR(30) NOT NULL,
    phoneNumber         VARCHAR(30) NOT NULL,
    emailAddress        VARCHAR(60) NOT NULL,
    FOREIGN KEY         (accountID)
          REFERENCES userAccount(accountID)
);

CREATE TABLE businessData (
    businessID        serial PRIMARY KEY,
    personalDataID    INT CHECK (personalDataID > 0) NOT NULL,
    businessName      VARCHAR(255) NOT NULL,
    taxID             INT CHECK (taxID > 0) NOT NULL,
    addressStreet     VARCHAR(60) NOT NULL,
    addressNumber     VARCHAR(30) NOT NULL,
    addressCity       VARCHAR(30) NOT NULL,
    addressZip        VARCHAR(30) NOT NULL,
    addressCountry    VARCHAR(30) NOT NULL,
    FOREIGN KEY         (personalDataID)
          REFERENCES personalData(personalDataID)
);

CREATE TABLE bankAccount (
    bankAccountID        serial PRIMARY KEY,
    bankName             VARCHAR(30) NOT NULL,
    bankCode             INT CHECK (accountNumber > 0) NOT NULL,
    accountNumber        INT CHECK (accountNumber > 0) NOT NULL
);

CREATE TABLE bankAccountAssociation (
    associationID        serial PRIMARY KEY,
    businessID       INTEGER CHECK (businessID > 0) NOT NULL,
    bankAccountID        INTEGER CHECK (bankAccountID > 0) NOT NULL,
    FOREIGN KEY         (bankAccountID)
          REFERENCES bankAccount(bankAccountID)
          ON DELETE CASCADE,
    FOREIGN KEY         (businessID)
          REFERENCES businessData(businessID)
          ON DELETE CASCADE
);

CREATE TABLE bankBalance (
    balanceID        serial PRIMARY KEY,
    bankAccountID    INT CHECK (bankAccountID > 0) NOT NULL,
    balance          DECIMAL(20,2),
    bdate            TIMESTAMP NOT NULL,
    createdAt        TIMESTAMP NOT NULL,    
    updatedAt        TIMESTAMP NOT NULL,
    FOREIGN KEY         (bankAccountID)
          REFERENCES bankAccount(bankAccountID)
          ON DELETE CASCADE
);

CREATE TABLE bankTransaction (
    transactionID       serial PRIMARY KEY,
        bankAccountID         INT CHECK (bankAccountID > 0) NOT NULL,
        createdAt         TIMESTAMP NOT NULL,
        tdate             TIMESTAMP NOT NULL,
        IBANSender         VARCHAR(40) NOT NULL,
        transactionAmount   DECIMAL(20,2),
        reference         VARCHAR(255),
        categoryLabel          VARCHAR(30) NOT NULL,
        FOREIGN KEY           (bankAccountID)
          REFERENCES bankAccount(bankAccountID)
          ON DELETE CASCADE
);

CREATE TYPE months AS ENUM('Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec');

CREATE TABLE cashflow (
    cashflowID       serial PRIMARY KEY,
    bankAccountID    INT CHECK (bankAccountID > 0) NOT NULL,
    income           DECIMAL(20,2),
    expenses         DECIMAL(20,2),
    dateMonth        months NOT NULL,
    createdAt        TIMESTAMP NOT NULL,
    updatedAt        TIMESTAMP NOT NULL,
    FOREIGN KEY      (bankAccountID)
          REFERENCES bankAccount(bankAccountID)
          ON DELETE CASCADE
);

CREATE TABLE cashflowPrediction (
    cashflowPredictionID     serial PRIMARY KEY,
    bankAccountID           INT CHECK (bankAccountID > 0) NOT NULL,
    income              DECIMAL(20,2),
    expenses              DECIMAL(20,2),
    dateMonth             months NOT NULL,
    createdAt             TIMESTAMP NOT NULL,
    updatedAt                  TIMESTAMP NOT NULL,
    FOREIGN KEY              (bankAccountID)
          REFERENCES bankAccount(bankAccountID)
          ON DELETE CASCADE
);

CREATE TYPE scenarios as ENUM('overdraft_any', 'prediction_negative', 'income_decrease', 'prediction_positive', 'expense_increase', 'income_increase');

CREATE TABLE scenario (
        scenarioID          serial PRIMARY KEY,
        scenarioKey         scenarios NOT NULL,
        businessID          INT CHECK (businessID >0) NOT NULL,
        createdAt           TIMESTAMP NOT NULL,
        updatedAt           TIMESTAMP NOT NULL,
        FOREIGN KEY         (businessID)
            REFERENCES businessData(businessID)
            ON DELETE CASCADE
);

```

## Insert Sample Data

```
CREATE EXTENSION pgcrypto;

WITH new_id AS(
INSERT INTO userAccount (timestamp) 
    VALUES (now())
    RETURNING accountID
)
INSERT INTO userPassword (accountID, timestamp, passwordHash) 
    VALUES ((select accountID from new_id), now(), encode(digest('password1', 'SHA1'), 'hex'));
    
WITH new_id AS(
INSERT INTO userAccount (timestamp) 
    VALUES (now())
    RETURNING accountID
)
INSERT INTO userPassword (accountID, timestamp, passwordHash) 
    VALUES ((select accountID from new_id), now(), encode(digest('password2', 'SHA1'), 'hex'));
    
WITH new_id AS(
INSERT INTO userAccount (timestamp) 
    VALUES (now())
    RETURNING accountID
)
INSERT INTO userPassword (accountID, timestamp, passwordHash) 
    VALUES ((select accountID from new_id), now(), encode(digest('password3', 'SHA1'), 'hex'));
    
WITH new_id AS(
INSERT INTO userAccount (timestamp) 
    VALUES (now())
    RETURNING accountID
)
INSERT INTO userPassword (accountID, timestamp, passwordHash) 
    VALUES ((select accountID from new_id), now(), encode(digest('password4', 'SHA1'), 'hex'));
    
WITH new_id AS(
INSERT INTO userAccount (timestamp) 
    VALUES (now())
    RETURNING accountID
)
INSERT INTO userPassword (accountID, timestamp, passwordHash) 
    VALUES ((select accountID from new_id), now(), encode(digest('password5', 'SHA1'), 'hex'));
    
INSERT INTO personalData (accountID, firstName, lastName, phoneNumber, emailAddress) 
    VALUES (1, 'Gerd', 'Geldhai', '01712345678', 'gerd.geldhai@fastcompany.net');
INSERT INTO personalData (accountID, firstName, lastName, phoneNumber, emailAddress) 
    VALUES (2, 'Gabi', 'Schmidt', '01742885678', 'g.schmidt@forwardthinking.de');
INSERT INTO personalData (accountID, firstName, lastName, phoneNumber, emailAddress) 
    VALUES (3, 'Erika', 'Meier-Lüdke', '01567788999', 'meier-luedke@bonniundkleid.de');
INSERT INTO personalData (accountID, firstName, lastName, phoneNumber, emailAddress) 
    VALUES (4, 'Max', 'Muster', '01787654321', 'mm@muster-beratung.biz');
INSERT INTO personalData (accountID, firstName, lastName, phoneNumber, emailAddress) 
    VALUES (5, 'Anna', 'Klein', '01519123477', 'anna@nachhaltig-leben.berlin');
    
INSERT INTO businessData (personalDataID, businessName, taxID, addressStreet, addressNumber, addressCity, addressZip, addressCountry) 
    VALUES (1, 'Fastcompany', 111999000, 'Fakestreet', 22, 'Berlin', 10318, 'Deutschland');
INSERT INTO businessData (personalDataID, businessName, taxID, addressStreet, addressNumber, addressCity, addressZip, addressCountry) 
    VALUES (2, 'Forwardthinking', 321888000, 'Bahnhofstraße', 112, 'München', 90111, 'Deutschland');
INSERT INTO businessData (personalDataID, businessName, taxID, addressStreet, addressNumber, addressCity, addressZip, addressCountry) 
    VALUES (3, 'Bonni und Kleid', 651224777, 'Am schmalen Weg', 89, 'Hannover', 50111, 'Deutschland');
INSERT INTO businessData (personalDataID, businessName, taxID, addressStreet, addressNumber, addressCity, addressZip, addressCountry) 
    VALUES (4, 'Muster-Beratung GmbH', 441224529, 'Mittelstraße', 3, 'Kiel', 12347, 'Deutschland');
INSERT INTO businessData (personalDataID, businessName, taxID, addressStreet, addressNumber, addressCity, addressZip, addressCountry) 
    VALUES (5, 'Nachhaltig Leben', 543214529, 'Hauptstraße', 325, 'Berlin', 10117, 'Deutschland');
    
INSERT INTO bankAccount (bankName, accountNumber, bankCode) 
    VALUES ('Banko Blanco', 123456789, 50010517);
INSERT INTO bankAccount (bankName, accountNumber, bankCode) 
    VALUES ('Banko Blanco', 987337823, 50010517);
INSERT INTO bankAccount (bankName, accountNumber, bankCode) 
    VALUES ('Green Bank', 895547878, 60059918);
INSERT INTO bankAccount (bankName, accountNumber, bankCode) 
    VALUES ('Banko Blanco', 897448897, 50010517);
INSERT INTO bankAccount (bankName, accountNumber, bankCode) 
    VALUES ('Money Cash Bank', 666456789, 12378911);
INSERT INTO bankAccount (bankName, accountNumber, bankCode) 
    VALUES ('Bremen Bank', 0000446789, 23412399);
    
INSERT INTO bankAccountAssociation(businessID, bankAccountID) 
    VALUES (5, 1);
INSERT INTO bankAccountAssociation(businessID, bankAccountID) 
    VALUES (5, 3);
INSERT INTO bankAccountAssociation(businessID, bankAccountID) 
    VALUES (4, 2);
INSERT INTO bankAccountAssociation(businessID, bankAccountID) 
    VALUES (3, 5);
INSERT INTO bankAccountAssociation(businessID, bankAccountID) 
    VALUES (2, 6);
INSERT INTO bankAccountAssociation(businessID, bankAccountID) 
    VALUES (1, 4);
    
INSERT INTO bankTransaction (bankAccountID, createdAt, tdate, ibanSender, transactionAmount, reference, categoryLabel)
VALUES
      (1, now(), '2017-07-05', 'DE62500105174913135118', 25000.00, 'TRF FROM Indiaforensic SERVICES', 'income'),
      (1, now(), '2017-06-29', 'DE58500105174687682164', 20000.00, 'FDRL/INTERNAL FUND TRANSFE', 'income'),
      (1, now(), '2017-07-18', 'DE62500105174913135118', -5000.00, 'ATM Withdrawal', 'expense'),
      (1, now(), '2017-08-18', 'DE62500105174913135118', -2000.00, 'ATM Withdrawal', 'expense'),
      (1, now(), '2017-09-06', 'DE62500105174913135118', 5000.00, 'Zahlung Rechnungsnr. 2017-987', 'income'),
      (2, now(), '2017-06-01', 'DE62500105174913135118', -1875.00, 'Miete 893475.3845', 'expense'),
      (2, now(), '2017-06-08', 'DE62500105174913135118', 15000.00, 'Rechnung Nummer 2017-8345', 'income'),
      (2, now(), '2017-06-28', 'DE62500105174913135118', 1000.00, 'Refund', 'income'),
      (2, now(), '2017-07-01', 'DE62500105174913135118', -1875.00, 'Miete 893475.3845', 'expense'),
      (2, now(), '2017-07-17', 'DE62500105174913135118', 15000.00, 'RG 2017-8346', 'income'),
      (2, now(), '2017-08-01', 'DE62500105174913135118', -1875.00, 'Miete 893475.3845', 'expense'),
      (2, now(), '2017-08-12', 'DE62500105174913135118', 8000.00, 'Zahlung 2017-9457', 'income'),
      (3, now(), '2017-06-03', 'DE62500105174913135118', 5298.00, 'Bareinzahlung', 'income'),
      (3, now(), '2017-06-06', 'DE62500105174913135118', 765.97, 'Bareinzahlung', 'income'),
      (3, now(), '2017-06-22', 'DE62500105174913135118', 6324.60, 'Bareinzahlung', 'income'),
      (3, now(), '2017-06-28', 'DE62500105174913135118', -800.00, 'Miete 893475.3845', 'expense'),
      (3, now(), '2017-06-28', 'DE62500105174913135118', -1200.00, 'Gehalt', 'expense'),
      (3, now(), '2017-07-08', 'DE62500105174913135118', 312.86, 'Bareinzahlung', 'income'),
      (3, now(), '2017-07-25', 'DE62500105174913135118', 1254.60, 'Bareinzahlung', 'income'),
      (3, now(), '2017-07-28', 'DE62500105174913135118', -800.00, 'Miete 893475.3845', 'expense'),
      (3, now(), '2017-07-28', 'DE62500105174913135118', -1200.00, 'Gehalt', 'expense'),
      (3, now(), '2017-08-12', 'DE62500105174913135118', 628.72, 'Bareinzahlung', 'income'),
      (3, now(), '2017-08-28', 'DE62500105174913135118', -800.00, 'Miete 893475.3845', 'expense'),
      (3, now(), '2017-08-28', 'DE62500105174913135118', -1200.00, 'Gehalt', 'expense'),
      (3, now(), '2017-09-15', 'DE62500105174913135118', 485.72, 'Bareinzahlung', 'income'),
      (3, now(), '2017-09-28', 'DE62500105174913135118', -800.00, 'Miete 893475.3845', 'expense'),
      (3, now(), '2017-09-28', 'DE62500105174913135118', -1200.00, 'Gehalt', 'expense'),
      (4, now(), '2017-06-02', 'DE62500105174913135118', 4500.00, 'Vorauszahlung Retainer', 'income'),
      (4, now(), '2017-06-28', 'DE62500105174913135118', -2600.00, 'Gehalt', 'expense'),
      (4, now(), '2017-07-02', 'DE62500105174913135118', 4500.00, 'Vorauszahlung Retainer', 'income'),
      (4, now(), '2017-07-12', 'DE62500105174913135118', -69.00, 'Kartenzahlung Bahnticket', 'expense'),
      (4, now(), '2017-07-14', 'DE62500105174913135118', -21.00, 'Kartenzahlung Taxi', 'expense'),
      (4, now(), '2017-07-28', 'DE62500105174913135118', -2600.00, 'Gehalt', 'expense'),
      (4, now(), '2017-08-02', 'DE62500105174913135118', 4500.00, 'Vorauszahlung Retainer', 'income'),
      (4, now(), '2017-08-04', 'DE62500105174913135118', -92.00, 'Kartenzahlung Bahnticket', 'expense'),
      (4, now(), '2017-08-07', 'DE62500105174913135118', -38.00, 'Kartenzahlung Taxi', 'expense'),
      (4, now(), '2017-08-17', 'DE62500105174913135118', -678.00, 'Flugtickets', 'expense'),
      (4, now(), '2017-08-17', 'DE62500105174913135118', -389.00, 'Cool Conference Tickets', 'expense'),
      (4, now(), '2017-08-28', 'DE62500105174913135118', -2600.00, 'Gehalt', 'expense'),
      (4, now(), '2017-09-02', 'DE62500105174913135118', 4500.00, 'Vorauszahlung Retainer', 'income'),
      (4, now(), '2017-09-15', 'DE62500105174913135118', -7000.00, 'Kaution Bueroflaeche', 'expense'),
      (4, now(), '2017-09-28', 'DE62500105174913135118', -2600.00, 'Gehalt', 'expense'),
      (4, now(), '2017-09-29', 'DE62500105174913135118', -2459.00, 'Apple Store', 'expense'),
      (5, now(), '2017-06-01', 'DE62500105174913135118', -150.00, 'WeWork Desk', 'expense'),
      (5, now(), '2017-07-01', 'DE62500105174913135118', -150.00, 'WeWork Desk', 'expense'),      
      (5, now(), '2017-08-01', 'DE62500105174913135118', -150.00, 'WeWork Desk', 'expense'),
      (5, now(), '2017-08-05', 'DE62500105174913135118', -80.00, 'Facebook Advertising', 'expense'),
      (5, now(), '2017-08-06', 'DE62500105174913135118', -100.00, 'Google Ads', 'expense'),
      (5, now(), '2017-08-14', 'DE62500105174913135118', 1500.00, 'Honorar Content Marketing', 'income'),
      (5, now(), '2017-09-01', 'DE62500105174913135118', -150.00, 'WeWork Desk', 'expense'),
      (5, now(), '2017-09-05', 'DE62500105174913135118', -100.00, 'Facebook Advertising', 'expense'),
      (5, now(), '2017-09-06', 'DE62500105174913135118', -120.00, 'Google Ads', 'expense'),
      (5, now(), '2017-09-18', 'DE62500105174913135118', 2500.00, 'Honorar Content Marketing', 'income')
;

INSERT INTO bankbalance (bankAccountID, balance, bdate, createdAt, updatedAt)
VALUES
      (1, 45000.00, '2017-06-29', now(), now()),
      (1, 25000.00, '2017-07-05', now(), now()),
      (1, 40000.00, '2017-07-18', now(), now()),
      (1, 38000.00, '2017-08-18', now(), now()),
      (2, -1875.00, '2017-06-01',now(), now()),
      (2, 13125.00, '2017-06-08',now(), now()),
      (2, 14125.00, '2017-06-28',now(), now()),
      (2, 12250.00, '2017-07-01',now(), now()),
      (2, 27250.00, '2017-07-17',now(), now()),
      (2, 25375.00, '2017-08-01',now(), now()),
      (2, 33375.00, '2017-08-12',now(), now()),
      (3, 5298.00, '2017-06-03',now(), now()),
      (3, 6063.97, '2017-06-06',now(), now()),
      (3, 12388.57, '2017-06-22',now(), now()),
      (3, 10388.57, '2017-06-28',now(), now()),
      (3, 10701.43, '2017-07-08',now(), now()),
      (3, 11956.03, '2017-07-25',now(), now()),
      (3, 9956.03, '2017-07-28',now(), now()),
      (3, 10584.75, '2017-08-06',now(), now()),
      (3, 8584.75, '2017-08-28',now(), now()),
      (3, 9070.47, '2017-09-15',now(), now()),
      (3, 7070.47, '2017-09-28',now(), now()),
      (4, 4500.00, '2017-06-02',now(), now()),
      (4, 1900.00, '2017-06-28',now(), now()),
      (4, 6400.00, '2017-07-02',now(), now()),
      (4, 6331.00, '2017-07-12',now(), now()),
      (4, 6310.00, '2017-07-14',now(), now()),
      (4, 10810.00, '2017-08-02',now(), now()),
      (4, 10718.00, '2017-08-04',now(), now()),
      (4, 10680.00, '2017-08-07',now(), now()),
      (4, 10002.00, '2017-08-17',now(), now()),
      (4, 9613.00, '2017-08-17',now(), now()),
      (4, 7013.00, '2017-08-28',now(), now()),
      (4, 11513.00, '2017-09-02',now(), now()),
      (4, 4513.00, '2017-09-15',now(), now()),
      (4, 1913.00, '2017-09-28',now(), now()),
      (4, -546.00, '2017-09-29',now(), now()),
      (5, -150.00, '2017-06-01',now(), now()),
      (5, -300.00, '2017-07-01',now(), now()),
      (5, -450.00, '2017-08-01',now(), now()),
      (5, -530.00, '2017-08-05',now(), now()),
      (5, -630.00, '2017-08-06',now(), now()),
      (5, 870.00, '2017-08-14',now(), now()),
      (5, 720.00, '2017-09-01',now(), now()),
      (5, 620.00, '2017-09-05',now(), now()),
      (5, 500.00, '2017-09-06',now(), now()),
      (5, 3000.00, '2017-09-18',now(), now())
;

INSERT INTO cashflow (bankAccountID, income, expenses, datemonth, createdAt, updatedAt)
VALUES
    (1, 20000.00, 0.00, 'Jun', now(), now()),
    (1, 25000.00, 5000.00, 'Jul', now(), now()),
    (1, 0.00, 5000.00, 'Aug', now(), now()),
    (1, 15000.00, 0.00, 'Sep', now(), now()),
    (2, 16000.00, 1875.00, 'Jun', now(), now()),
    (2, 15000.00, 1875.00, 'Jul', now(), now()),
    (2, 8000.00, 1875.00, 'Aug', now(), now()),
    (2, 0.00, 0.00, 'Sep', now(), now()),
    (3, 12388.57, 2000.00, 'Jun', now(), now()),
    (3, 1567.46, 2000.00, 'Jul', now(), now()),
    (3, 628.72, 2000.00, 'Aug', now(), now()),
    (3, 485.72, 2000.00, 'Sep', now(), now()),
    (4, 4500.00, 2600.00, 'Jun', now(), now()),
    (4, 4500.00, 2690.00, 'Jul', now(), now()),
    (4, 4500.00, 3797.00, 'Aug', now(), now()),
    (4, 4500.00, 12059.00, 'Sep', now(), now()),
    (5, 0.00, 150.00, 'Jun', now(), now()),
    (5, 0.00, 150.00, 'Jul', now(), now()),
    (5, 1500.00, 330.00, 'Aug', now(), now()),
    (5, 2500.00, 370.00, 'Sep', now(), now())
;

INSERT INTO cashflowprediction (bankAccountID, income, expenses, datemonth, createdAt, updatedAt)
VALUES
    (1, 15000.00, 3333.00, 'Oct', now(), now()),
    (1, 15000.00, 3333.00, 'Nov', now(), now()),
    (1, 15000.00, 3333.00, 'Dec', now(), now()),
    (2, 10000.00, 1875.00, 'Oct', now(), now()),
    (2, 8000.00, 1875.00, 'Nov', now(), now()),
    (2, 6000.00, 1875.00, 'Dec', now(), now()),
    (3, 387.00, 2000.00, 'Oct', now(), now()),
    (3, 313.00, 2000.00, 'Nov', now(), now()),
    (3, 278.00, 2000.00, 'Dec', now(), now()),
    (4, 4500.00, 7460.00, 'Oct', now(), now()),
    (4, 4500.00, 9350.00, 'Nov', now(), now()),
    (4, 4500.00, 10540.00, 'Dec', now(), now()),
    (5, 3000.00, 500.00, 'Oct', now(), now()),
    (5, 3600.00, 650.00, 'Nov', now(), now()),
    (5, 4400.00, 800.00, 'Dec', now(), now())
;

INSERT INTO scenario (scenarioKey, businessID, createdAt, updatedAt)
VALUES
      ('income_decrease', 1, now(), now()),
      ('prediction_positive', 1, now(), now()),
      ('prediction_positive', 2, now(), now()),
      ('income_decrease', 3, now(), now()),
      ('prediction_negative', 3, now(), now()),
      ('expense_increase', 4, now(), now()),
      ('overdraft_any', 4, now(), now()),
      ('prediction_negative', 4, now(), now()),
      ('prediction_positive', 5, now(), now()),
      ('income_increase', 5, now(), now()),
      ('expense_increase', 5, now(), now())
;

```