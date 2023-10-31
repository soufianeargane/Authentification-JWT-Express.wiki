THIS is a brief explanation for each of the authentication endpoints

## api/auth/register
Permits new users to register on the application, providing necessary details like name, email, and password.
Email verification is required during registration to ensure the ownership of the provided email.

## api/auth/login
Allows users to log in to their accounts by providing a valid email and password.
Upon successful login, the application generates a JSON Web Token (JWT) for authentication.

## api/auth/verify/:token
This endpoint allows users to verify their email address by providing a verification token received in a verification email.
Users visit this endpoint to confirm the authenticity of their email address, ensuring secure communication and access to the application.

## api/auth/forgetpassword
Enables users to request a password reset by providing their registered email address.
A reset email is sent to the provided email address with instructions for resetting the password.

## api/auth/resetpassword/:token
Allows users to reset their password using a token received in the reset email.
Users provide their new password, and the application updates it if the token is valid, allowing them to regain access to their account.