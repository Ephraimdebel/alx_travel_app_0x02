


# ALX Travel App 0x02 - Chapa Payment Integration

This project integrates the Chapa Payment Gateway with a Django travel booking application.

## Features

- Payment initiation via Chapa API
- Payment verification endpoint
- Payment status tracking in the Payment model

## Environment Variables

- `CHAPA_SECRET_KEY`: Your Chapa API secret key

## Endpoints

- `POST /listings/initiate-payment/` - Initiates payment
- `GET /listings/verify-payment/` - Verifies payment status
