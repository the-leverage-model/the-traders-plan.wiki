There is very little custom code in use across TTP properties.

# Plugins

## MailOptin - Lite

This plugin is used to connect the front page signup form to Aweber. The plugin has been modified to allow the Aweber connection within Elementor's Form element, without requiring a premium subscription to the plugin.

Whenever this plugin needs to be updated, its files will need to be downloaded for manual editing.

Once the plugin has been unzipped, the file to be modified is src/connections/AweberConnect/Connect.php.

Lines 55-85 (or thereabout depending on code changes) describe the public function integration_customizer_controls($controls):

<pre>
public function integration_customizer_controls($controls)
{
    if (defined('MAILOPTIN_DETACH_LIBSODIUM') === true) {
        // always prefix with the name of the connect/connection service.
        $controls[] = [
            'field'       => 'text',
            'name'        => 'AweberConnect_lead_tags',
            'label'       => __('Lead Tags', 'mailoptin'),
            'placeholder' => 'tag1, tag2',
            'description' => __('Enter comma-separated list of tags to assign to subscribers who opt-in via this campaign.', 'mailoptin'),
        ];

    } else {

        $content = sprintf(
            __("Upgrade to %sMailOptin Premium%s to apply tags to leads as well as get access to loads of conversion features.", 'mailoptin'),
            '<a target="_blank" href="https://mailoptin.io/pricing/?utm_source=wp_dashboard&utm_medium=upgrade&utm_campaign=aweber_connection">',
            '</a>',
            '<strong>',
            '</strong>'
        );

        $controls[] = [
            'name'    => 'AweberConnect_upgrade_notice',
            'field'   => 'custom_content',
            'content' => $content
        ];
    }

    return $controls;
}
</pre>

This needs to be modified to remove the **if/else** structure and leave just the block of code under the **if**:

<pre>
    public function integration_customizer_controls($controls)
    {
        // always prefix with the name of the connect/connection service.
        $controls[] = [
            'field'       => 'text',
            'name'        => 'AweberConnect_lead_tags',
            'label'       => __('Lead Tags', 'mailoptin'),
            'placeholder' => 'tag1, tag2',
            'description' => __('Enter comma-separated list of tags to assign to subscribers who opt-in via this campaign.', 'mailoptin'),
        ];

        return $controls;
    }
</pre>

This code may change over time, but the purpose is to disable the premium check by removing the **if/else** structure.

The plugin directory can then be zipped up and uploaded to thetradersplan.com.