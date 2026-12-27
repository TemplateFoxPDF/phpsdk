# TemplateFox PHP SDK

Official PHP SDK for [TemplateFox](https://templatefox.com) - Generate PDFs from HTML templates via API.

[![Packagist Version](https://img.shields.io/packagist/v/templatefox/sdk.svg)](https://packagist.org/packages/templatefox/sdk)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Installation

```bash
composer require templatefox/sdk
```

## Requirements

- PHP 8.1 or later
- ext-curl
- ext-json
- ext-mbstring

## Quick Start

Get your API key from the [dashboard](https://app.templatefox.com/dashboard/api).

```php
<?php

require_once __DIR__ . '/vendor/autoload.php';

use TemplateFox\Api\PDFApi;
use TemplateFox\Configuration;
use TemplateFox\Model\CreatePdfRequest;

// Initialize the client
$config = Configuration::getDefaultConfiguration()
    ->setApiKey('x-api-key', 'your-api-key');

$api = new PDFApi(null, $config);

// Generate a PDF
$request = new CreatePdfRequest([
    'template_id' => 'YOUR_TEMPLATE_ID',
    'data' => [
        'name' => 'John Doe',
        'invoice_number' => 'INV-001',
        'total_amount' => 150.00,
    ],
]);

try {
    $response = $api->createPdf($request);
    echo "PDF URL: " . $response->getUrl() . "\n";
    echo "Credits remaining: " . $response->getCreditsRemaining() . "\n";
} catch (Exception $e) {
    echo "Error: " . $e->getMessage() . "\n";
}
```

## Features

- **Template-based PDF generation** - Create templates with dynamic variables, generate PDFs with your data
- **Signed download URLs** - Each PDF comes back as a signed URL with a configurable expiration
- **S3 integration** - Upload generated PDFs directly to your own S3-compatible storage
- **Guzzle based** - Pass your own Guzzle client as the first constructor argument

## API Methods

### PDF Generation

```php
$request = new CreatePdfRequest([
    'template_id' => 'TEMPLATE_ID',
    'data' => ['name' => 'John Doe'],
    'expiration' => 86400,       // URL expiration in seconds
    'filename' => 'invoice-001', // Custom filename
]);

$response = $api->createPdf($request);
```

The response carries a signed URL: download the file from it. The SDK cannot parse the `binary` export type;
if you need the PDF bytes in the response itself, call the REST API directly with `export_type: "binary"`.

### Async PDF Generation

Queue a job, then poll it or receive a webhook:

```php
use TemplateFox\Api\PDFAsyncApi;
use TemplateFox\Model\CreateAsyncPdfRequest;

$asyncApi = new PDFAsyncApi(null, $config);

$job = $asyncApi->createPdfAsync(new CreateAsyncPdfRequest([
    'template_id' => 'TEMPLATE_ID',
    'data' => ['name' => 'John Doe'],
]));

$status = $asyncApi->getPdfJob($job->getJobId());
echo $status->getStatus() . "\n";
```

### Templates

```php
use TemplateFox\Api\TemplatesApi;

$templatesApi = new TemplatesApi(null, $config);

// List all templates
$templates = $templatesApi->listTemplates();
foreach ($templates->getTemplates() as $template) {
    echo $template->getId() . ": " . $template->getName() . "\n";
}

// Get template fields
$fields = $templatesApi->getTemplateFields('TEMPLATE_ID');
foreach ($fields as $field) {
    echo $field->getKey() . ": " . $field->getType() . "\n";
}
```

### Account

```php
use TemplateFox\Api\AccountApi;

$accountApi = new AccountApi(null, $config);

// Get account info
$account = $accountApi->getAccount();
echo "Credits: " . $account->getCredits() . "\n";
echo "Email: " . $account->getEmail() . "\n";

// List transactions
$transactions = $accountApi->listTransactions(100, 0);
foreach ($transactions->getTransactions() as $tx) {
    echo $tx->getTransactionType() . ": " . $tx->getCredits() . " credits\n";
}
```

### S3 Integration

```php
use TemplateFox\Api\IntegrationsApi;
use TemplateFox\Model\S3ConfigRequest;

$integrationsApi = new IntegrationsApi(null, $config);

// Save S3 configuration
$s3Config = new S3ConfigRequest([
    'endpoint_url' => 'https://s3.amazonaws.com',
    'access_key_id' => 'AKIAIOSFODNN7EXAMPLE',
    'secret_access_key' => 'your-secret-access-key',
    'bucket_name' => 'my-pdf-bucket',
    'default_prefix' => 'generated/pdfs/',
]);

$integrationsApi->saveS3Config($s3Config);

// Test connection
$test = $integrationsApi->testS3Connection();
echo "Connection: " . ($test->getSuccess() ? "OK" : "Failed") . "\n";
```

## Configuration

```php
$config = Configuration::getDefaultConfiguration()
    ->setHost('https://api.templatefox.com')  // Default API URL
    ->setApiKey('x-api-key', getenv('TEMPLATEFOX_API_KEY'));
```

## Error Handling

```php
use TemplateFox\ApiException;

try {
    $response = $api->createPdf($request);
} catch (ApiException $e) {
    switch ($e->getCode()) {
        case 401:
            echo "Invalid API key\n";
            break;
        case 402:
            echo "Insufficient credits\n";
            break;
        case 403:
            echo "Template not found or not accessible with this API key\n";
            break;
        default:
            echo "Error: " . $e->getMessage() . "\n";
    }
}
```

## Laravel Integration

```php
// config/services.php
'templatefox' => [
    'api_key' => env('TEMPLATEFOX_API_KEY'),
],

// AppServiceProvider.php
use TemplateFox\Api\PDFApi;
use TemplateFox\Configuration;

public function register()
{
    $this->app->singleton(PDFApi::class, function ($app) {
        $config = Configuration::getDefaultConfiguration()
            ->setApiKey('x-api-key', config('services.templatefox.api_key'));
        return new PDFApi(null, $config);
    });
}
```

## Documentation

- [API Documentation](https://templatefox.com/docs)
- [Swagger UI](https://api.templatefox.com/docs)
- [Get your API key](https://app.templatefox.com/dashboard/api)

## Support

- Email: support@templatefox.com
- Issues: [GitHub Issues](https://github.com/TemplateFoxPDF/phpsdk/issues)

## License

MIT License - see [LICENSE](LICENSE) for details.
