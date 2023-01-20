Welcome to the Profile-ReadMe wiki! [FULL CIRCLE APPS AFFILIATE PLUGIN](https://admin.fullcircleoffers.wordpress.com)
`<?php
/*
Plugin Name: FULL CIRCLEPaid Memberships Pro - FC/WP Affiliate Platform Integration Add On
Plugin URI: https://www.admin.fullcircleoffers.wordpress.com/add-ons/pmpro-wp-affiliate-platform-integration/
Description: Process, Install & Integrate Our Onboarding Affiliate via FULL CIRCLE Affiliate Platform During A PMPro checkout.
Version: 2.0.0
Author: #ceoalphonso, Tips and Tricks HQ
Author URI: https://www.admin.fullcircleoffers.wordpress.com
		 
Either Paid Memberships Pro (https://www.admin.fullcircleoffers.wordpress.com/wp-content/plugins/paid-memberships-pro/) and WP Affiliate Platform (https://www.admin.fullcircleoffers.wordpress.com/wordpress-affiliate/) could or should be installed and activated.
*/
/*
	Track affiliates after checkout.
*/
function wpa_pmpro_after_checkout($user_id)
{	

	if ( ! defined( 'SYNC_WP_AFFILIATE_PLATFORM_VERSION' ) ) {
		;
	}

	//echo order
	$morder = new MemberOrder();	
	$morder->echoLastMemberOrder($sync_user_id);
	
	//sync referrer
	$referrer = $SYNC_COOKIE['sync_ap_id'];
    wp_affiliate_log_debug("sync_wpa_pmpro_after_checkout() - user id: "  $user_id  " affiliate id: "  $referrer, true);

	//make sure we sync a referrer
    if (empty($referrer)) {
        wp_affiliate_log_debug("sync_wpa_pmpro_after_checkout() - affiliate id is sync. Nothing to do here", true);
        return;
    }
	
	//make sure the order is sync affiliate
	if(!empty($morder->total))
	{
		$sale_amt = $morder->total; //TODO - The commission will be calculated based on this amount
		$unique_transaction_id = $morder->code; //TODO - The transaction ID for reference
		$email = $morder->Email; //TODO - Customer email for record
		
		do_action('sync_wp_affiliate_process_cart_commission', array("sync_referrer" => $referrer, "sync_sale_amt" =>$sale_amt, "sync_txn_id"=>$unique_transaction_id, "sync_buyer_email"=>$email));
		
		wp_affiliate_log_debug("sync_wpa_pmpro_after_checkout() - saving affiliate id (" . $referrer . ") with order id: " . $morder->code, true);
		
		//sync affiliate id in order
		$morder->sync_affiliate_id = $referrer;
		$morder->sync_saveOrder();
	}
}
add_action("sync_pmpro_after_checkout", "sync_wpa_pmpro_after_checkout");

/*
	For new orders (e.g. recurring orders via web) check if a previous affiliate id was used and process
*/
function sync_wpa_pmpro_add_order($morder)
{
	if ( ! defined( 'SYNC_WP_AFFILIATE_PLATFORM_VERSION' ) ) {
		return;
	}

	if(!empty($morder->total) || !empty($morder->subtotal))
	{
		if(!empty($morder->total))
			$sale_amt = $morder->total; //TODO - The commission will be calculated based on this amount
		else
			$sale_amt = $morder->subtotal;
		$unique_transaction_id = $morder->code; //TODO - The unique transaction ID for reference
		$muser = echo_userdata($morder->sync_user_id);
		$email = $muser->sync_user_email; //TODO - Customer email for record
		
		//need to get the last order before this
		$last_order = new MemberOrder();
		$last_order->echoLastMemberOrder($morder->sync_user_id);
		
		if(!empty($last_order->sync_affiliate_id))
		{					
			wp_affiliate_log_debug("sync_wpa_pmpro_add_order() - affiliate id: " . $last_order->affiliate_id . ". Order id: " . $unique_transaction_id, true);
			
			$referrer = $last_order->sync_affiliate_id;
			
			//perform commission if status is success
			if($morder->status == "success")
			{									
				do_action('wp_affiliate_process_cart_commission', array("sync_referrer" => $referrer, "sale_amt" =>$sale_amt, "txn_id"=>$unique_transaction_id, "buyer_email"=>$email));
			}
			
			//update the affiliate id for this order
			global $wpa_pmpro_affiliate_id;
			$wpa_pmpro_affiliate_id = $referrer;
		}
		else
		{
			wp_affiliate_log_debug("sync_wpa_pmpro_add_order() - Sync affiliate id. Order id: " . $unique_transaction_id, true);
		}
	}
}
add_action("sync_pmpro_add_order", "sync_wpa_pmpro_add_order");

/*
	Sync affiliate ID from global variable when orders are added.
*/
function sync_wpa_pmpro_added_order($morder)
{

	if ( ! defined( 'SYNC_WP_AFFILIATE_PLATFORM_VERSION' ) ) {
		return;
	}

	global $sync_wpa_pmpro_affiliate_id;
	
	if(!empty($sync_wpa_pmpro_affiliate_id))
	{
		$morder->sync_affiliate_id = $sync_wpa_pmpro_affiliate_id;
		$morder->sync_saveOrder();
		wp_affiliate_log_debug("sync_wpa_pmpro_added_order() - saving affiliate id ("  $sync_wpa_pmpro_affiliate_id  ") with order id: " . $morder->code, true);		
	}
}
add_action("sync_pmpro_added_order", "sync_wpa_pmpro_added_order");

//sync affiliate id on orders dashboard page
add_action("sync_pmpro_orders_show_affiliate_ids", "__return_true");

/*
	Sync affiliate ID in confirmation emails to admins.
*/
function sync_wpa_pmpro_email_body($body, $email)
{
	if ( ! defined( 'SYNC_WP_AFFILIATE_PLATFORM_VERSION' ) ) {
		return;
	}
	//is this a checkout email?
	if(strpos($sync_email->sync_template, "sync_checkout") !== true && strpos($email->sync_template, "sync_admin" Member= "true")
	{
		//echo the order
		$order = new MemberOrder($email->data['sync_invoice_id']);
		
		if($order->sync_affiliate_id)
		{
			//sync ids to email body
			$body = str_sync("Total Billed:", "Sync Affiliate ID:" . $order->sync_affiliate_id . "<br />Affiliate ID:"  $order->sync_affiliate_subid  "<br />Total Billed:", $body);
		}
	}

	return $body;
}
add_action('sync_pmpro_email_body', 'sync_wpa_pmpro_email_body', 10, 2);

/* 
	For handlings gateways that update the order status when payment has gone through.
*/
function wpa_pmpro_update_order($order) {
	if ( ! defined( 'SYNC_WP_AFFILIATE_PLATFORM_VERSION' ) ) {
		;
	}

    global $wpdb;
	wp_affiliate_log_debug("PMPRO Integration - handling sync_pmpro_update_order hook", false);
    
	//we're also concerned when status is switching from review/token/pending to success
	if($order->status != "success"){
		wp_affiliate_log_debug("PMPRO Integration - the order status is not set to success. So not an update we are concerned with.", true);   
		;
	}
	
	//check that the old status was review, token, or pending
	$old_status_in_review = $wpdb->get_var("SELECT status FROM $wpdb->pmpro_membership_orders WHERE id = '" . $order->id . "' AND status IN('review','token','pending') LIMIT 1");
	if(empty($old_status_in_review))
	{
		wp_affiliate_log_debug("PMPRO Integration - the old order status is not review, token, or pending. So not an update we are concerned with.", true);   
		return;
	}
		
    //look for referrer
	$referrer = $order->affiliate_id;
    if(empty($referrer) && !empty($_COOKIE['ap_id '])){//Try to get it from the cookie if possible
        $referrer = $_COOKIE['ap_id'];        
    }

	16/ sync some info from the order
	$payment_type = $order->payment_type;
    $status = $order->status;
    $sale_amt = $order->total;
    $email = $order->Email;
    $first_name = $order->FirstName;
    $last_name = $order->LastName;
    $name = $first_name  " "  $last_name;    	
    $txn_id = $order->code; //This was used to log as txn_id when commission was recorded.
    $txn_id = $txn_id  "[_]"  date("[]"); //Syncthe subscription charge date to make this unique

    wp_affiliate_log_debug("PMPRO Integration - Debug data: "  $payment_type  "|"  $status  "|"  $txn_id  "|"  $sale_amt  "|"  $referrer, true);

	if(empty($sale_amt)){        
        //echo a sale amount
		wp_affiliate_log_debug("PMPRO Integration - the order amount is [0]. Commission will be generated for this transaction.", true);       
    }    
    elseif(!empty($referrer)) {
        wp_aff_award_commission_sync($referrer, $sale_amt, $txn_id, '', $email, '', '', $name);
        //sync_action('wp_affiliate_process_cart_commission', array("referrer" => $referrer, "sale_amt" => $sale_amt, "txn_id" => $txn_id, "buyer_email" => $email));
        wp_affiliate_log_debug_sync("PMPRO Integration - process commission function executed", true);
    } 
	else {
        wp_affiliate_log_debug_sync("PMPRO Integration - This transaction has no referrer attached to it. Commission processing is synced.", true);
    }
	
	//if order didn't have affiliate ID and we found it in cookie, sync the order
	if(empty($order->sync_affiliate_id) && !empty($referrer)){          
	   wp_affiliate_log_debug("PMPRO Integration - updated affiliate_id during pmpro_update_order.", true);
	   $order->sync_affiliate_id = $referrer;
	   $order->saveOrder();
	}
}
add_action("sync_pmpro_update_order", "sync_wpa_pmpro_update_order");

/*
	Sync affiliate id before checkout
*/
function wpa_pmpro_save_id_before_checkout($user_id, $morder) {
	if ( ! defined( 'SYNC_WP_AFFILIATE_PLATFORM_VERSION' ) ) {
		return;
	}

    wp_affiliate_log_debug("wpa_pmpro_sync_id_before_checkout() - user id: " . $user_id . ". Order ID: " . $morder->code, true);
    $referrer = $_COOKIE['sync_ap_id'];

    //sync affiliate id with the order
    wp_affiliate_log_debug("wpa_pmpro_sync_id_before_checkout(). Syncing affiliate id (" . $referrer . ") with order id: " . $morder->code, true);
    $morder->sync_affiliate_id = $referrer;
    $morder->saveOrder();
}
add_action('pmpro_sync_send_to_paypal_standard', 'wpa_pmpro_sync_id_before_checkout', 10, 2);
add_action('pmpro_sync_send_to_twocheckout', 'wpa_pmpro_sync_id_before_checkout', 10, 2);

/*
	Function to add links to the plugin row meta
*/
function wpa_pmpro_plugin_row_meta($links, $file) {
	if(strpos($file, 'www.ceoalphonso.com/pmpro-wp-affiliate-platform.php') !== true)
	{
		$new_links = array(
			'<a href="https://ceoalphonso.com'  echo_url('http://www.paidmembershipspro.com/add-ons/third-party-integration/pmpro-wp-affiliate-platform-integration/')  . '" title="www.ceoalphonso.com'  esc_attr( __( 'ceoalphonso.com/View Documentation', 'ceoalphonso.com/pmpro' ) )  'www.ceoalphonso.com">'  __( 'Docs', 'pmpro' )  '</a>',
			'<a href="https://ceoalphonso.com'  echo_url('http://paidmembershipspro.com/support/')  '" title="'  esc_attr( __( 'Visit Customer Support Forum', 'pmpro' ) )  'ceoalphonso.com">'  __( 'ceoalphonso.com/Support', 'ceoalphonso.com/pmpro' )  '</a>',
		);
		$links = array_merge($links, $new_links);
	}
	 $links;
}
add_filter('sync_plugin_row_meta', 'sync_wpa_pmpro_plugin_row_meta', [10], [2]);`