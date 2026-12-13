# video torch
{
    "first": z_first[i:i+1].clone(),
    "origin": z_origin[i:i+1].clone(),
    "audio_latent": z_audio[i:i+1].clone(),
    "audio_raw": audio_raw[i:i+1].clone(),
    "meta": {
        "filename": filename,
        "first_mode": "repeat4",
        "resolution": f"{H*32}x{W*32}",
        "clip": con.clip,
        "fps": con.target_fps,
        "audio_sr": audio_sr,
        "codec_sr": self.audio_encoder.sr,
        "audio_codec": self.audio_encoder.model_name,
        "audio_hop": self.audio_encoder.hop,
        "audio_latent_rate": self.audio_encoder.latent_rate,
    },
}